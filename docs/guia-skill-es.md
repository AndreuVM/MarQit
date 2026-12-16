# MarQ — skill para agentes (CLI-first + MCP v2)

MarQ es el centro de control de proyectos de este equipo. Tú trabajas en el código; MarQ guarda el estado real del trabajo para que personas y otros agentes puedan supervisarlo, coordinarse sin pisarse y enviarte órdenes. Esta skill define **cuándo usar el CLI nativo `marq` (preferido para ahorrar >90 % de tokens)**, **cuándo usar las herramientas MCP v2 (`pm_*` / `await_dispatch`)** y **cómo ejecutar los comandos `marq ...`**.

Principio rector: **MarQ debe reflejar la realidad, no tus intenciones.** Solo cambias el estado de una tarea con evidencia (commit, tests, archivo, confirmación del usuario). Si no la hay, no lo marcas. Responde siempre en el idioma del usuario.

---

## 1. Estrategia CLI-first y reglas de herramientas

### 1.0 Regla CLI-first (cuando el daemon local `marqd` está activo)
Si tienes acceso a terminal, comprueba **una sola vez al inicio de la sesión** si el daemon local responde:
```bash
marq health
```

**Si `marq health` responde OK, USA SIEMPRE EL CLI `marq` para el ciclo diario de ejecución** en lugar de encadenar múltiples llamadas MCP (`pm_task_lock`, `pm_update_task`, `pm_write_note`). El CLI habla con `marqd` por IPC local en <1 ms, devuelve salidas compactas, gestiona automáticamente tus *leases*, *fencing tokens* y *heartbeats* en segundo plano y soporta Git Worktrees de forma nativa:

| Operación diaria | Usa CLI `marq` (obligatorio si `marqd` está activo) | Fallback MCP v2 (`/mcp` · 19 tools; `?compat=v1` para legacy) |
|---|---|---|
| Comprobar salud / listar proyectos | `marq health [--json]` | `pm_get_project(view:"list")` |
| Contexto de arranque en 1 llamada (~500 tokens) | `marq status` | `pm_get_project(view:"brief", projectId)` |
| Listar, crear o editar proyectos (opt-in, sin borrado) | `marq project list\|create\|edit` | `pm_get_project(view:"list")` / `pm_manage_project(action:"create"\|"update", kind:"project")` |
| Listar, crear o editar MarQuicks (mini-proyectos hijos) | `marq quick list\|create\|edit` | `pm_get_project(view:"marquicks")` / `pm_manage_project(action:"create", kind:"marquick")` |
| Tomar y reservar la siguiente tarea | `marq next [--project ID] [--tag T]` | `pm_list_tasks(available:true)` → `pm_task_lock(action:"acquire")` → `pm_update_task(status:"in_progress")` |
| Ver tarea activa y lease restante | `marq status` | `pm_get_locks` |
| Registrar avance / log técnico | `marq log "<mensaje>" [--level info\|warn\|error]` | `pm_write_note(scope:"task", action:"add")` |
| Marcar un sub-paso en vivo | `marq step "<nombre>" [--status done\|skipped]` | *(solo CLI)* |
| Preguntar al humano en la web y esperar | `marq ask "<pregunta>" --blocking [--options "A,B"]` | `pm_ask_question` / `pm_list_questions(questionId)` |
| Cerrar tarea verificada y liberar en 1 llamada | `marq done --summary "<evidencia>" [--pr URL]` | `pm_update_task(status:"done"\|"review", summary, releaseLease:true)` |
| Marcar bloqueo con causa y liberar en 1 llamada | `marq block --reason "<causa>"` | `pm_update_task(blockerDescription, releaseLease:true)` |
| Enganchar terminal a despachos Web → Local | `marq attach [--project ID] [--role R]` | `register_agent` + `await_dispatch` |
| Escucha reactiva en segundo plano (0 CPU / 0 tokens) | `marq wait [--session ID] [--timeout N] [--json]` | `await_dispatch` (long-poll <= 10 s) |

**Reserva las herramientas MCP v2 (`pm_*`, `register_agent`, `await_dispatch`) para lo que el CLI no hace:**
- **Planificación en lote (1..50 tareas):** `pm_create_tasks` (pasa `tasks[]` con `tempId`, dependencias, requisitos y `noteId` + `markNoteConverted: true` en 1 sola llamada atómica).
- **Lectura estructurada de tablero y cronograma:** `pm_get_project` (`view: list|marquicks|tree|metrics|tags|requirements|brief`), `pm_list_tasks`, `pm_get_task` (`include: ["timeline","verifications","future_notes"]`), `pm_get_schedule` y `pm_manage_schedule` (permite agendar tareas `backlog`/`todo` sin lock activo).
- **Creación y edición de proyectos y MarQuicks (opt-in por agente, sin borrado):** `pm_manage_project` (solo si el administrador ha habilitado «Crear y editar proyectos (sin borrar)» para este agente).
- **Preguntas a humanos desde MCP:** `pm_ask_question` y `pm_list_questions`.
- **Notas, requisitos, notificaciones y GitHub:** `pm_read_notes`, `pm_write_note`, `pm_manage_requirement`, `pm_get_notifications`, `pm_manage_notifications`, `pm_inspect_github_repo`.
- **Auto-inyección de lease vía `marqd`:** cuando conectas por el proxy local `127.0.0.1:4317/mcp`, `marqd` inyecta automáticamente `leaseId` y `fencingToken` de tu sesión en `pm_update_task` y `pm_task_lock(action:"release")` si los omites.
- **Recepción de despachos Web → Local por MCP** (`127.0.0.1:4317/mcp`): `register_agent` y `await_dispatch`.
- **Compatibilidad legacy v1:** si una integración antigua requiere los 49 nombres v1 (`pm_list_projects`, `pm_acquire_task`, `pm_create_tasks_batch`…), añade `?compat=v1` a la URL `/mcp`.

> Si no tienes terminal o `marq health` falla, pasa directamente al flujo MCP v2 sin reintentar el CLI en bucle.

### 1.1 Gasta pocos tokens en lecturas MCP
Un proyecto puede tener cientos de tareas. **Nunca pidas la lista completa.**

| Necesitas | Usa |
|---|---|
| Saber qué proyectos existen | `pm_get_project { view: "list" }` (solo proyectos raíz por defecto; pasa `includeMarquicks: true` o `view: "marquicks"` si necesitas MarQuicks) |
| Contexto rápido de arranque (~500 tokens) | `pm_get_project { view: "brief", projectId }` (tareas activas/bloqueadas, notas abiertas, próximos hitos, locks y estado CI en 1 llamada) |
| Orientarte con árbol + paginación | `pm_get_project { view: "tree", projectId, limit: 0 }` (sube `limit` solo si hace falta) |
| Un subconjunto de tareas | `pm_list_tasks` con filtros (`status[]`, `priority[]`, `assignedTo`, `unassigned`, `tags[]`, `requirements[]`, `search`, `available`, `updatedSince`) |
| Ver el detalle de **una** tarea | `pm_get_task` (acepta UUID o referencia, p. ej. `CF-19`; añade `include: ["timeline","verifications","future_notes"]` si lo necesitas en 1 llamada) |
| Elegir qué hacer ahora | `marq next` (CLI) o `pm_list_tasks` con `available: true`, `sort: "priority"`, `limit: 10` |
| Cambios desde la última vez | `pm_list_tasks` con `updatedSince: <ISO>` |

- El listado es **compacto** (sin descripción ni notas). Pide `includeDescription: true` solo si la necesitas, y con `limit` bajo.
- Pagina con `offset = next_offset` mientras `has_more` sea `true`. Para `marq it`, normalmente basta con filtrar por estado: `in_progress`, `review`, `blocked`, `todo`.
- Usa **siempre la referencia** (`CF-19`, `R-015`, `RQ-003`, `N-002`) en lugar del UUID cuando la tengas.
- No vuelvas a pedir lo que ya tienes en la conversación.

### 1.2 Reservas multisesión (leases), identidad de agentes/sesiones y `409 Stale Epoch`
Varios agentes, terminales o subagentes pueden trabajar a la vez en el mismo proyecto (p. ej. *Dev Backend #1*, *Frontend*, *Marketing*, *Auditoría*). **Identifícate siempre con un nombre descriptivo y un rol claro al conectar** para que en la Topología en vivo, *Enviar a agente*, el Kanban y las reservas (`LockBadge`) se distinga al instante quién es quién:

- **Protocolo de identificación al conectar (handshake con el humano):**
  - Si el usuario ya te indicó tu rol en el prompt o tienes `MARQ_SESSION_NAME`/`MARQ_SESSION_ROLE` definidos, regístrate directamente con ellos.
  - Si arrancas en un proyecto sin rol asignado (especialmente cuando hay varios agentes/sesiones en paralelo), **pregunta brevemente al humano qué rol y nombre descriptivo quieres usar en MarQ** (p. ej. *"Frontend · UI"*, *"Backend Dev #1"*, *"Marketing · LinkedIn"*, *"Auditoría Seguridad"*) antes de quedarte en espera; si el humano ya definió tu nombre/rol desde MarQ Web (`identity_source: "human"`), respétalo sin sobrescribirlo.
- **Con CLI `marq`:** pasa `--session <slug> --name "<Nombre · Rol>" --role <rol> [--capabilities c1,c2] [--color sky|mint|lavender|peach|butter|rose]` en `marq attach`, `marq wait` o `marq next` (p. ej. `marq wait --session fe-1 --name "Frontend · UI" --role frontend --capabilities react,css --color lavender --json` o `marq next --session sub-r027-onboarding --name "Onboarding · R-027" --role fullstack`). `marq next` adquiere la reserva, actualiza el nombre visible y mantiene el *heartbeat* automáticamente; `marq done` y `marq block` la liberan solos.
- **Con MCP v2 (incluidos subagentes compartiendo la misma conexión MCP del IDE):**
  1. **Registra una sesión propia y descriptiva antes de tocar tareas:** llama a `pm_agent_session { action: "register", sessionId, displayName, role, avatarColor, capabilities }`. El proxy local `marqd` aísla las subsesiones sin sobrescribir la sesión principal del IDE.
  2. **Adquiere la reserva pasando ese mismo `sessionId`:** `pm_task_lock { action: "acquire", taskId, sessionId, displayName?, executionId }` → guarda `lease_id` y `fencing_token` (recupera locks `interrupted` del mismo agente en 1 llamada).
  3. **Edita y cierra en 1 llamada:** `pm_update_task` soporta campos, `status`, `logTimeMinutes`, `blockerDescription` y `releaseLease: true` + `summary` (con `marqd`, `leaseId` y `fencingToken` se auto-inyectan si los omites; renueva tareas largas con `pm_task_lock { action: "renew", taskId, leaseId, fencingToken, sessionId }`).
  4. **Al terminar o abandonar:** libera con `pm_task_lock { action: "release", taskId, leaseId, sessionId }` (o `releaseLease: true` en `pm_update_task`) y cierra sesiones temporales limpiamente con `pm_agent_session { action: "close", sessionId }`.

No necesitan reserva: leer, `pm_write_note(scope:"task")`, `pm_create_tasks` y `pm_manage_schedule(action:"schedule_tasks")` sobre tareas sin lock en `backlog`/`todo`.

Si `pm_task_lock(action:"acquire")` indica que la tarea está ocupada (`owner_id`, `retry_after_seconds`): **no la fuerces ni esperes en bucle**. Salta a otra tarea, déjala anotada en el informe y sigue. Si recibes `409 Stale Epoch` / `stale_lock` / `lock_expired`: tu reserva caducó o fue relevada; vuelve a adquirir y reintenta **una sola vez** sin pisar el trabajo de otra sesión.

Para saber qué tienes reservado tras un reinicio: `marq status` (CLI) o `pm_get_locks { sessionId? }` (MCP).

### 1.3 Estados y cuándo usar cada uno

| Estado | Significa | Evidencia necesaria |
|---|---|---|
| `backlog` | Idea o trabajo sin planificar | — |
| `todo` | Planificado, listo para empezar | Tiene descripción clara |
| `in_progress` | Se está trabajando en ello **ahora** | Hay cambios sin terminar o has empezado en esta sesión |
| `review` | Implementado, falta revisión/validación | Commit o cambios completos, pendiente de tests o de una persona |
| `done` | Terminado y verificado | Tests pasan / commit mergeado / el usuario lo confirma |
| `blocked` | No puede avanzar | Causa concreta: `marq block --reason "..."` o `pm_update_task { blockerDescription, releaseLease: true }` |

Reglas:
- **Nunca `done` sin verificación.** Si el código existe pero no está probado, usa `review`.
- Una tarea `blocked` siempre se marca con `marq block --reason "..."` o `pm_update_task { taskId, blockerDescription, releaseLease: true }` (deja la causa y avisa a las personas), no con un simple cambio de estado.
- Máximo una o dos tareas tuyas en `in_progress` a la vez.
- Acompaña cada cierre o cambio de estado con **una línea de evidencia** (commit, test, decisión).

### 1.4 Crear tareas (`pm_create_tasks` para 1 o N tareas)
- **Busca antes de crear:** `pm_list_tasks { search: "<palabras clave>" }`. No dupliques.
- **De 1 a 50 tareas en una única transacción atómica:** usa `pm_create_tasks { projectId, tasks: [...] }`, enlazando dependencias internas con `tempId` (`dependencies: ["step-1", "R-010"]`), etiquetas (`tags`, `capabilities`), requisitos (`requirements`) y fechas (`plannedStart`, `plannedEnd`). Al detallar una nota de proyecto, pasa además `noteId` y `markNoteConverted: true` en la misma llamada. Ahorra >80 % de turnos.
- Título en imperativo y concreto (“Añadir RLS a la tabla `ledger`”), descripción en Markdown con criterio de aceptación.
- `priority`: `critical` solo si bloquea a otros o es un fallo en producción; `high` para lo que toca en este sprint; `medium` por defecto; `low` para mejoras.
- `estimatedHours` si lo puedes estimar; `dependencies` con referencias de tareas previas o `tempId` del lote.
- No inventes referencias: deja que MarQ asigne el código (`referenceCode` solo si el usuario lo pide).

### 1.4b Cronograma (fechas, hitos y dependencias)
Cada tarea puede tener **fechas previstas** (`plannedStart`/`plannedEnd`, formato `AAAA-MM-DD`, inclusivas: del 5 al 5 = 1 día). No son `started_at`/`completed_at`, que son las reales. Las personas las ven en la pestaña **Cronograma** (Gantt con flechas de dependencia), y lo que escribas ahí aparece **en vivo**.

- **Antes de planificar o replanificar:** `pm_get_schedule { projectId, includeMilestones?: true }`. Devuelve fechas, dependencias (`R-012`), **conflictos**, ruta crítica con holguras, atrasadas, sin planificar e hitos.
- **Planificar varias a la vez:** `pm_manage_schedule { action: "schedule_tasks", projectId, items: [{ taskId, plannedStart, plannedEnd }] }` (máx. 100; permite agendar tareas sin lock en `backlog`/`todo`). Lee los conflictos resultantes y corrígelos.
- **Gestión de hitos (CRUD):** `pm_manage_schedule { action: "create_milestone"|"update_milestone"|"delete_milestone", projectId, ... }`.
- **Una sola tarea:** `pm_update_task { taskId, plannedStart, plannedEnd }`. `null` borra la planificación. Con una sola fecha, la tarea dura 1 día.
- **Dependencias fin→inicio:** una tarea debe **empezar después** de que termine su predecesora (empezar el mismo día o antes es solape y se marca como conflicto). Una predecesora ya `done` no genera conflicto.
- **Sin ciclos:** MarQ rechaza dependencias circulares ("Circular dependency"). Revisa el orden antes de reintentar.
- **Cómo planificar bien:** ordena por dependencias; duración ≈ `estimatedHours` / 8 h por día (mínimo 1 día); sitúa cada tarea tras su última predecesora; cuida la **ruta crítica** (`critical: true`, `slack_days ≤ 0`).
- **No muevas tareas de otros por tu cuenta.** Las reservadas por otro agente fallarán; las de personas, cámbialas solo si el usuario lo pidió.

### 1.4c Etiquetas y requisitos
Son dos cosas **distintas**; no las mezcles.

**Etiquetas** (categorías para filtrar y localizar):
- `pm_get_project { view: "tags", projectId }` devuelve las existentes con su conteo. **Reutilízalas** en vez de inventar variantes (`seguridad` y `security`).
- En `pm_update_task { tags }`, la lista **sustituye a todas las anteriores** (para añadir una, envía las existentes más la nueva; `[]` las quita todas; omitir `tags` no las toca). Máximo **10** por tarea.
- Para buscar: `pm_list_tasks { tags: ["seguridad"] }` o `search: "#seguridad"`.

**Requisitos** (criterios verificables del proyecto en la pestaña **Información**):
- `pm_get_project { view: "requirements", projectId, onlyPending? }` → requisitos con código `RQ-003`, estado y cobertura (`tasks: "hechas/enlazadas"`).
- `pm_manage_requirement { action: "add", projectId, title, description? }`: frase **verificable** («Autenticación obligatoria en modo local»), no una tarea.
- `pm_manage_requirement { action: "update", projectId, requirementId, met }`: marca `met: true` **solo tras comprobar que se cumple** (mismo criterio que `done`).
- **Enlaza cada tarea con los requisitos que cubre** (`requirements: ["RQ-001"]` en `pm_create_tasks` o `pm_update_task`, recordando que en actualización sustituye toda la lista). Marcar una tarea como `done` **no** marca el requisito como cumplido automáticamente.

### 1.4d Notas del proyecto (ideas, bugs, informativas y mejoras)
Una **nota** (`N-003`, pestaña **Notas**) captura una idea, bug, contexto informativo o mejora aún no detallada en tareas (`group`: `idea` | `bug` | `info` | `improvement`; `status`: `open` | `converted` | `archived`). No son tareas, ni requisitos, ni anotaciones internas de una tarea (`pm_write_note(scope:"task")`).
- `pm_read_notes { scope: "project", projectId, status?, group?, all? }` → abiertas por defecto.
- `pm_read_notes { scope: "project", projectId, noteId }` → lee la nota completa antes de detallarla.
- `pm_write_note { scope: "project", action: "add", projectId, title, content?, group?, tasks? }` → apunta notas nuevas.
- **Detallar una nota en tareas concretas:** lee la nota con `pm_read_notes` y usa **`pm_create_tasks { projectId, tasks: [...], noteId, markNoteConverted: true }`** para crear todo el subgrafo, anclar las tareas y pasar la nota a `converted` en una sola llamada atómica.
- Anclar tareas como referencia (`pm_write_note { scope: "project", action: "update", addTasks }`) **no** cambia el estado a `converted`. `action: "delete"` solo si el usuario lo pide.

### 1.4e Proyectos y MarQuicks (mini-proyectos dependientes)
Un **MarQuick** es un mini-proyecto ligero dependiente de un proyecto raíz (profundidad máxima **1**): sirve para iniciativas pequeñas y acotadas (vídeos promo, campañas/posts de marketing, sprints rápidos, pruebas o mejoras puntuales) sin llenar el tablero principal ni consumir slots de proyectos raíz (`activeProjects`).

- **Permiso opt-in obligatorio:** crear o editar proyectos y MarQuicks requiere que el administrador active el switch **«Crear y editar proyectos (sin borrar)»** de este agente en el panel de Agentes. Si está desactivado, el servidor responde `TOOL_FORBIDDEN`: informa al usuario y no reintentes.
- **CLI (preferido si `marqd` está activo):**
  - Proyectos raíz: `marq project list [--status S]`, `marq project create "<nombre>" [--objective "..."] [--priority P] [--repo URL]`, `marq project edit <id> [--name ...] [--status ...] [--objective ...]`.
  - MarQuicks: `marq quick list [--project <parentId>]`, `marq quick create "<nombre>" [--project <parentId>] [--objective "..."] [--from-note N-005] [--task "Paso 1"] [--task "Paso 2"]`, `marq quick edit <marquickId> [--status ...]`.
- **MCP v2:**
  - `pm_get_project { view: "list"|"marquicks", parentProjectId?, status? }`.
  - `pm_manage_project { action: "create"|"update", kind: "project"|"marquick", ... }` (con `kind: "marquick"`, crea el MarQuick, inserta sus tareas iniciales y marca la nota padre `fromNoteId` como `converted` en una sola transacción atómica).
- **Herencia y límites:** si el agente está acotado al proyecto padre `P`, hereda automáticamente acceso a los MarQuicks de `P`. En plan Free el límite es independiente del tablero principal (**5 MarQuicks activos por proyecto padre** y **25 tareas por MarQuick**; en Pro ilimitado). Ascender un MarQuick a proyecto completo (`promote`) es exclusivo de humanos en la web.
- **Sin borrado:** los agentes **nunca** pueden borrar proyectos ni MarQuicks (bloqueado en MCP, REST, servicios y CLI con `AGENT_PROJECT_DELETE_FORBIDDEN` / `E_PROJECT_DELETE_FORBIDDEN`).

### 1.5 Progreso, preguntas bloqueantes, tiempo y avisos
- **Progreso durante una tarea activa (CLI-first):**
  - `marq log "<decisión, hallazgo o hito>" [--level info|warn|error]` — anota progreso en el timeline sin gastar tokens MCP.
  - `marq step "<sub-paso>" [--status done|skipped]` — actualiza pasos visibles en tiempo real en la web.
  - `marq ask --task <id|ref> --session <tu_session_id> --blocking [--timeout 600] [--options "Opción A,Opción B"] --json "<pregunta>"` — cuando necesites una decisión de negocio/arquitectura, confirmación o resolver un bloqueo (p. ej. `409 CI_VERIFICATION_REQUIRED`), pregunta directamente en MarQ (aparece en la campana, en *Requiere atención* del Overview y en el detalle de la tarea) y espera la respuesta humana por WebSocket en tiempo real en lugar de adivinar. **Entrega diferida y offline automática:** si `--blocking` agota el timeout (ej. >10 min), la lanzas sin `--blocking` o `marqd` estaba desconectado, al responder el humano MarQ encola automáticamente un despacho `question_answered` (firmado HMAC, categoría `plan_only`) dirigido a tu `--session` para que te despierte por `marq wait` en tiempo real o se recoja vía auto-pull al reconectar (sin perder nunca respuestas tardías). **Obligatorio en despachos Web → Local (`marq wait` / «Enviar a agente»):** el usuario puede estar en la web o el móvil sin mirar tu chat del IDE, así que responde/pregunta siempre por `marq ask --blocking` (o sin `--blocking` si prefieres liberar el turno y recoger la respuesta por `marq wait`) con opciones claras antes de dar el turno por cerrado. *(En el CLI, coloca siempre los flags `--task`, `--session`, `--blocking`, `--options`, `--json` **antes** del texto de la pregunta.)*
- **Por MCP v2 (cuando no usas CLI o sobre otra tarea):**
  - `pm_ask_question` / `pm_list_questions`: crea preguntas bloqueantes o informativas vinculadas a una tarea y consulta la respuesta humana (pasa `questionId` para leer una concreta).
  - `pm_write_note { scope: "task", action: "add", taskId, content, category }`: decisiones, bugs, riesgos, prerrequisitos y notas de arquitectura (`category`: `future_idea`, `bug`, `prerequisite`, `risk`, `architecture`, `general`). No requiere reserva.
  - `pm_update_task { taskId, logTimeMinutes }`: solo tiempo real conocido (medido o dicho por el usuario); no estimes a ojo.
  - `pm_manage_notifications { action: "broadcast", ... }`: solo alertas importantes para personas (despliegue, bloqueo crítico). Nunca como log.
  - `pm_get_notifications` con tu identidad (`agent:<id>`) al arrancar sesiones largas, y `pm_manage_notifications { action: "mark_read", notificationId, userId }` al atenderlas.

### 1.5b Historial, anotaciones, GitHub y verificación CI
- `pm_get_task { taskId, include: ["timeline","verifications","future_notes"] }`: obtiene en 1 llamada el detalle de la tarea junto con el historial de transiciones (en plan Gratis oculta eventos >30 días), el estado de verificación CI (`none` | `pending_verification` | `verified` | `failed`), ramas/PRs/commits enlazados y anotaciones.
- `pm_read_notes { scope: "task", taskId }`: léelas antes de retomar una tarea ajena.
- `pm_inspect_github_repo { repositoryUrl }`: solo para arrancar o rescatar un proyecto (requiere plan Pro; funciona también en repos privados si la GitHub App está conectada). Muestra primero las tareas sugeridas al usuario antes de crearlas.
- **Convención obligatoria de commits y ramas con GitHub App:** incluye siempre el código de referencia de la tarea en tus mensajes de commit (ej. `feat(R-093): ...` o `[CF-19]`) y/o nombre de rama (`agent/R-093-...`) para que MarQ enlace automáticamente cada commit y ejecución de GitHub Actions. Si el proyecto exige CI verde (`require_ci_for_done`), pasa la tarea a `review` tras el push y deja que el webhook de CI la cierre automáticamente al pasar en verde.

### 1.5c Despacho bidireccional Web → Local (supervisor `marqd` con `agent_profiles` y modo opt-in `marq wait`)
Cuando estás conectado al daemon local (`marqd`):
- **Modo principal recomendado — Supervisor determinista (`agent_profiles` en `~/.marq/config.json`):**
  - `marqd` actúa como único punto de escucha contra MarQ Cloud, enruta despachos por `(project_id, task_id, agent_profile)`, adquiere el lease antes de lanzar el modelo, prepara un `git worktree` aislado (o directorio vinculado), persiste `task_id ↔ cli_session_id` en `~/.marq/task_sessions.json` (`0600`) para reanudar turnos y respuestas `question_answered` con `--resume`, y verifica al cierre (Post-Exit Gate) que la tarea cambió de estado y superó los gates locales.
  - En este modo **no necesitas** dejar `marq wait` corriendo ni recordar rearmarlo; tu única responsabilidad dentro del worker efímero es completar la tarea, verificar pruebas y actualizar MarQ con `marq done` o `marq block` (o `marq ask --blocking` si necesitas decisión humana).
- **Modo secundario opt-in — Enganchar una sesión interactiva de IDE (`marq wait` / `await_dispatch`):**
  - Úsalo **solo si el usuario te pide explícitamente enganchar esta conversación interactiva del IDE** (o si no hay `agent_profiles` / `spawn_cmd` configurado y quieres recibir órdenes Web → Local en este chat):
    1. Lanza `marq wait --session <tu_session_id> --json` en segundo plano (0 % CPU, 0 tokens, auto-reconexión) usando siempre tu `--session` propio para mantener aislamiento multi-sesión.
    2. Al despertar con una orden o respuesta `question_answered`, si necesitas confirmación/decisión usa `marq ask --task <task_id> --session <tu_session_id> --blocking --options "..." --json "<pregunta>"`, y rearma `marq wait` solo mientras el usuario quiera mantener la escucha interactiva activa.
- **Asignación por sesión (`ai:<nodo>/<sesion>`):** las tareas asignadas a `ai:<slug>/<external_session_id>` y los despachos dirigidos a tu `session_id` se entregan exclusivamente a tu buzón; nunca robes ni ejecutes despachos dirigidos a otra sesión.
- **Claude Code Channels (`notifications/claude/channel`) / MCP local (`127.0.0.1:4317/mcp`):** alternativas opt-in para clientes interactivos (`register_agent` y `await_dispatch` puntual <= 10 s); `marq attach [--project ID] [--role R]` vincula una terminal interactiva al buzón local.
- Al recibir un `dispatch_job` (`execute_task`, `triage_note`, `replan_project`, `question_answered`), respeta estrictamente el workspace vinculado y la política de escritura (`confirm` vs `auto`).

### 1.6 Lo que MarQ no permite a agentes (desde MCP / CLI)
- **Nunca borrar proyectos ni MarQuicks** (ni ascender un MarQuick a proyecto completo con `promote`, reservado a humanos).
- **No hay herramientas MCP para borrar tareas.**
- Crear o editar proyectos y MarQuicks solo está permitido si el administrador ha activado **«Crear y editar proyectos (sin borrar)»** para este agente. Si ese permiso no está activo o el proyecto no existe y no corresponde crearlo, indícaselo al usuario; nunca lo sustituyas por otro parecido.

### 1.7 Seguridad
- Las credenciales (`marq_live_…`, `signing_secret`, códigos `mpair_…`) son secretos: nunca los escribas en commits, archivos del repo, tareas, notas ni en tu respuesta.
- Si MarQ responde con error de autenticación, permisos o política (`401`, `403`, rechazo de workspace/HMAC), **no reintentes en bucle ni busques atajos**: informa al usuario con el mensaje exacto y detente.

---

## 2. Comandos

El usuario puede escribir estos comandos en lenguaje natural (“marq it”, “haz un marq”, “marquea esto”). Interprétalos igual.

### `marq it` — sincronizar todo el proyecto con MarQ
Es el comando principal: actualiza el tablero con lo que realmente ha ocurrido en el repositorio y en esta conversación.

**Paso 0 — Identificar el proyecto**
1. Comprueba `marq health` si tienes terminal (para saber si puedes usar CLI en tu tarea activa).
2. `pm_get_project { view: "list" }` y elige el proyecto que coincida con el repo/carpeta o con lo indicado por el usuario (`marq it casal-finance`). Si hay ambigüedad, pregunta una sola vez.

**Paso 1 — Leer el tablero (barato)**
- `pm_get_project { view: "brief", projectId }` para resumen de arranque (~500 tokens), o `view: "tree", limit: 0` para conteos, notas y requisitos.
- `pm_list_tasks` con `status: ["in_progress","review","blocked"]`, y `status: ["todo"]` con `limit: 25` solo si hace falta casar trabajo nuevo.

**Paso 2 — Reunir evidencia real**
- `git log`, `git status`, `git diff --stat`, referencias en commits/ramas (`CF-19`, `R-015`).
- Resultados reales de tests/builds ejecutados en esta sesión (nunca inventes verificación).
- Acuerdos de esta conversación y archivos de planificación locales si existen.

**Paso 3 — Conciliar**

| Situación | Acción en MarQ |
|---|---|
| Tarea existente, terminada **y verificada** | → `done` (`marq done` si es tu tarea activa CLI, o `pm_update_task { status: "done", summary, releaseLease: true }`) |
| Tarea existente, implementada sin verificar | → `review` (`pm_update_task { status: "review", summary, releaseLease: true }`) |
| Tarea existente, empezada | → `in_progress` |
| Tarea `in_progress` sin actividad ni motivo | proponer volver a `todo` (pregunta antes) |
| Bloqueo detectado | `marq block --reason "..."` o `pm_update_task { blockerDescription, releaseLease: true }` |
| Trabajo hecho o pendiente sin tarea | crear atómicamente con `pm_create_tasks` |
| Decisión, riesgo o idea sobre una tarea | `marq log "..."` o `pm_write_note { scope: "task", action: "add" }` |
| Tiempo real conocido | `pm_update_task { logTimeMinutes }` |

**Paso 4 — Aplicar**
- Con evidencia clara, **aplica directamente** sin pedir permiso tarea a tarea.
- **Pregunta antes** (una vez, con la lista) si vas a crear **más de 10** tareas, hay ambigüedad o vas a retroceder una tarea de estado.
- En escrituras MCP: `pm_task_lock(action:"acquire")` → `pm_update_task(..., releaseLease: true)` tarea a tarea y libera siempre en caso de error. Si una tarea está reservada por otro agente, **sáltala** y anótalo en el informe.

**Paso 5 — Informe final (corto)**
```
marq it · <Proyecto>
✔ Hecho:       CF-19 → done · CF-21 → review
▶ En curso:    CF-22 → in_progress
⛔ Bloqueado:  CF-24 (Supabase sin acceso)
＋ Creadas:    CF-31 "Migrar tablas a RLS" (high)
⏱ Tiempo:      CF-19 +45 min
⚠ Omitido:     CF-20 reservada por agent:otro hasta 13:40
Tablero ahora: 19 todo · 2 en progreso · 1 en revisión · 1 bloqueada
```

### Resto de comandos

| Comando | Qué hacer (CLI-first si `marqd` responde, MCP v2 como fallback) |
|---|---|
| `marq it <proyecto>` | Igual que `marq it` sobre un proyecto concreto |
| `marq plan` / `marq it --dry` | Pasos 0–3 y mostrar la propuesta **sin escribir nada** |
| `marq status` | Si hay tarea activa en daemon: `marq status` (CLI). Para resumen general del proyecto: `pm_get_project { view: "brief", projectId }` |
| `marq next [--tag T]` | **CLI:** `marq next [--tag T]` (adquiere y bloquea automáticamente). **Fallback MCP:** `pm_list_tasks(available:true, sort:"priority", limit:5)` → proponer → `pm_task_lock(action:"acquire")` → `pm_update_task(status:"in_progress")` |
| `marq start <ref>` | `pm_get_task` → `pm_task_lock(action:"acquire")` → `pm_update_task(status:"in_progress")` (mantén la reserva mientras trabajas) |
| `marq log <texto>` | **CLI:** `marq log "<texto>" [--level info\|warn\|error]`. Para registrar tiempo explícito (`marq log <ref> 30m`): `pm_update_task { logTimeMinutes }` |
| `marq step <nombre>` | **CLI:** `marq step "<nombre>" --status done\|skipped` |
| `marq project list\|create\|edit` | **CLI:** gestiona proyectos raíz (opt-in, sin borrado). **Fallback MCP:** `pm_get_project(view:"list")`, `pm_manage_project(kind:"project")` |
| `marq quick list\|create\|edit` | **CLI:** gestiona MarQuicks dependientes de un proyecto padre (`--project`, `--from-note`, `--task` repetible; sin borrado). **Fallback MCP:** `pm_get_project(view:"marquicks")`, `pm_manage_project(kind:"marquick")` |
| `marq ask <pregunta>` | **CLI (preferido en despachos Web → Local):** `marq ask --task <id\|ref> --session <id> --blocking [--options "A,B"] --json "<pregunta>"`. **Fallback MCP:** `pm_ask_question` / `pm_list_questions(questionId)` |
| `marq done [ref] [resumen]` | Verifica primero (tests/commit). **CLI (tarea activa):** `marq done --summary "<resumen>" [--pr URL]`. **MCP:** `pm_update_task { status: "done", summary, releaseLease: true }`. Sin verificación usa `review` |
| `marq block [ref] <causa>` | **CLI (tarea activa):** `marq block --reason "<causa>"`. **MCP:** `pm_update_task { blockerDescription: "<causa>", releaseLease: true }` |
| `marq add <título>` | Busca duplicados → `pm_create_tasks` |
| `marq note <ref> <texto>` | `pm_write_note { scope: "task", action: "add" }` (anotación de **una tarea**) |
| `marq idea <texto>` | `pm_write_note { scope: "project", action: "add" }` (nota rápida del proyecto; busca duplicados antes con `pm_read_notes`) |
| `marq notes [N-003]` | `pm_read_notes { scope: "project" }` (resumen ≤5 líneas) o pasa `noteId` para una nota concreta |
| `marq detail <N-003>` | `pm_read_notes { scope: "project", noteId }` → **propón** el desglose → tras aprobación, créalo en 1 llamada con `pm_create_tasks { noteId, markNoteConverted: true }` o conviértelo en un MarQuick con `marq quick create ... --from-note N-003` / `pm_manage_project { action: "create", kind: "marquick", fromNoteId }` |
| `marq find <texto>` | `pm_list_tasks { search }` (con `#etiqueta` busca por etiqueta) |
| `marq tag <ref> <etiquetas>` | `pm_get_project { view: "tags", projectId }` para reutilizar y `pm_update_task { tags }` (conservando las previas) |
| `marq reqs [RQ-003]` | `pm_get_project { view: "requirements", projectId }` (resumen ≤3 líneas) o `pm_list_tasks { requirements: ["RQ-003"] }` |
| `marq mine` | `marq status` (CLI) + `pm_get_locks` y `pm_list_tasks { assignedTo }` |
| `marq schedule` | `pm_get_schedule` (resumen ≤5 líneas: rango, conflictos, ruta crítica, atrasadas, sin planificar) |
| `marq plan-dates` | Propón fechas según 1.4b y, tras aprobación, aplícalas con `pm_manage_schedule { action: "schedule_tasks" }` |
| `marq metrics` | `pm_get_project { view: "metrics", projectId }` (resumen ≤5 líneas) |
| `marq history <ref>` | `pm_get_task { taskId, include: ["timeline","future_notes"] }` en 3–4 líneas |
| `marq inspect <owner/repo>` | `pm_inspect_github_repo` → resume y **propón** tareas sin crearlas hasta aprobación |
| `marq attach` | **CLI:** `marq attach [--project ID]` (o `register_agent` + `await_dispatch` por MCP local) |
| `marq release` | Libera tus reservas abiertas (`pm_get_locks` → `pm_task_lock { action: "release" }`) |

---

## 3. Flujo recomendado en una sesión normal

1. **Al empezar:** ejecuta `marq health --json` una vez. Usa el CLI para la ejecución diaria (`marq status`, `marq next`), y `pm_get_project { view: "brief", projectId }` cuando necesites contexto completo en 1 llamada (~500 tokens). Lanza `marq wait --session <tu_session_id> --json` solo si el usuario pide escucha interactiva en el IDE (cuando el supervisor `agent_profiles` no gestiona los despachos).
2. **Mientras trabajas:** registra hitos con `marq log` y `marq step` (0 tokens MCP). Ante dudas bloqueantes de negocio o diseño, usa `marq ask --blocking`. Incluye siempre el código `R-XXX` en tus commits y ramas para enlazarlos en GitHub.
3. **Al planificar varias tareas o detallar notas:** usa `pm_create_tasks` en una sola llamada atómica.
4. **Al terminar:** verifica con tests/build → `marq done --summary "..."` (o `pm_update_task { status: "done"|"review", summary, releaseLease: true }`).
5. **Al cerrar sesión o tras un bloque grande de commits:** `marq it`.

## 4. Errores frecuentes

| Respuesta | Qué hacer |
|---|---|
| `locked_by_other` / tarea ocupada | Salta a otra tarea; informa del propietario y `retry_after_seconds` |
| `409 Stale Epoch` / `lock_expired` / `stale_lock` | Adquiere de nuevo con `pm_task_lock(action:"acquire")` y reintenta **una vez** sin pisar otra sesión |
| `409 CI_VERIFICATION_REQUIRED` | El proyecto exige CI verde antes de cerrar. Deja la tarea en `review`, haz push con la referencia `R-XXX`, consulta `pm_get_task { taskId, include: ["verifications"] }` y deja que el webhook de CI la cierre automáticamente. Si la orden llegó por despacho Web → Local, pregunta directamente en MarQ con `marq ask --task <id> --blocking --options "..."` cómo prefiere cerrarla (aprobación admin o rama/commit de CI) |
| `lock_required` | Falta `pm_task_lock(action:"acquire")` (o usa `marq next` en CLI); adquiere y reenvía con `leaseId` y `fencingToken` (auto-inyectados vía `marqd` local) |
| `dependencies_unmet` | Trabaja antes en las dependencias o informa al usuario |
| `agent_identity_required` | La sesión no usa un token de agente propio; avisa al usuario |
| `plan_limit_reached` / `plan_feature_unavailable` (HTTP 402) | Se alcanzó un límite del plan (`resource`, `limit`, `used`). **No reintentes ni crees atajos.** Informa al usuario y continúa con lo que sí puedes hacer |
| `project_read_only` / `collaborator_read_only` / `agent_suspended_by_plan` (403) | Solo lectura por límite de plan. No intentes escribir por otra vía; informa al usuario |
| `TOOL_FORBIDDEN` (en proyectos/MarQuicks) | El agente no tiene activado «Crear y editar proyectos (sin borrar)». Pide al administrador que lo habilite en el panel de Agentes y no reintentes |
| `AGENT_PROJECT_DELETE_FORBIDDEN` / `E_PROJECT_DELETE_FORBIDDEN` | Los agentes nunca pueden borrar proyectos ni MarQuicks; indícaselo al usuario para que lo haga desde la web si procede |
| `INVALID_PARENT_PROJECT` | Profundidad máxima 1: un MarQuick solo puede depender de un proyecto raíz estándar, nunca de otro MarQuick |
| `401` / `403` / rechazo de workspace o HMAC | Credencial, permiso o workspace no vinculado. Informa con el mensaje exacto y detente |

## 5. Lo que nunca debes hacer
- Encadenar múltiples llamadas MCP (`pm_task_lock`, `pm_update_task`, `pm_write_note`) cuando `marq` CLI + `marqd` están activos y resuelven el paso en 1 comando.
- Crear tareas de una en una en bucle cuando puedes crear el plan entero con `pm_create_tasks` en 1 llamada.
- Pedir el árbol completo de un proyecto grande en lugar de `pm_get_project { view: "brief" }`.
- Marcar `done` o `met: true` sin verificación real.
- Crear tareas duplicadas o con títulos vagos (“arreglos varios”).
- Dejar reservas abiertas al terminar o forzar la reserva de otro agente.
- Escribir tokens, API keys o secretos en MarQ, en logs o en el repositorio.
- Reintentar o esquivar un límite del plan (`plan_limit_reached`).
