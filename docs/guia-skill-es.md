# MarQ — Guía de la skill para agentes (MCP v2)

MarQ es el centro de control de proyectos compartido para equipos humanos e IA. Tú trabajas en el proyecto; MarQ mantiene el estado real del trabajo para que personas y agentes en paralelo supervisen el avance, planifiquen el cronograma y colaboren sin pisarse.

Principio rector: **MarQ debe reflejar la realidad, no intenciones.** Solo pasa una tarea a `done` o un requisito a `met` con evidencia verificada (tests en verde, build completo, cambios integrados o confirmación explícita del usuario). Responde siempre en el idioma del usuario.

---

## 1. Catálogo compacto MCP v2 (19 herramientas)

El catálogo MCP v2 separa estrictamente **9 herramientas de solo lectura** de **10 herramientas de escritura**, evitando confirmaciones innecesarias al consultar el tablero:

| Área | Solo lectura | Escritura |
|---|---|---|
| Proyectos y MarQuicks | `pm_get_project` (`view`: `list`, `marquicks`, `tree`, `metrics`, `tags`, `requirements`, `brief`) | `pm_manage_project` (`action`: `create` o `update`; `kind`: `project` o `marquick`) |
| Tareas | `pm_list_tasks`, `pm_get_task` (`include`: `timeline`, `verifications`, `future_notes`) | `pm_create_tasks` (1 a 50 tareas en lote atómico), `pm_update_task` (campos, estado, tiempo, bloqueo, `summary`, `releaseLease`) |
| Notas | `pm_read_notes` (`scope`: `project` o `task`) | `pm_write_note` (`scope`: `project` o `task`; `action`: `add`, `update`, `delete`) |
| Reservas y sesiones | `pm_get_locks` | `pm_task_lock` (`action`: `acquire`, `renew`, `release`), `pm_agent_session` (`action`: `register`, `close`) |
| Cronograma e hitos | `pm_get_schedule` | `pm_manage_schedule` (`action`: `schedule_tasks`, `create_milestone`, `update_milestone`, `delete_milestone`) |
| Requisitos | `pm_get_project` (`view: "requirements"`) | `pm_manage_requirement` (`action`: `add`, `update`, `delete`) |
| Preguntas a humanos | `pm_list_questions` | `pm_ask_question` |
| Notificaciones | `pm_get_notifications` | `pm_manage_notifications` (`action`: `mark_read`, `broadcast`) |
| Inspección de repositorio | `pm_inspect_github_repo` | — |

---

## 2. Lecturas eficientes en tokens

Un proyecto puede tener cientos de tareas. **Nunca pidas el listado completo sin filtrar.**

| Necesitas | Llamada recomendada |
|---|---|
| Listar proyectos | `pm_get_project` con `view: "list"` (añade `includeMarquicks: true` o `view: "marquicks"` para MarQuicks) |
| Contexto rápido de arranque (~500 tokens) | `pm_get_project` con `view: "brief"` y `projectId` (tareas activas/bloqueadas, notas abiertas, próximos hitos, reservas y estado CI en una sola llamada) |
| Conteos y resumen del proyecto | `pm_get_project` con `view: "tree"`, `projectId` y `limit: 0` |
| Subconjunto concreto de tareas | `pm_list_tasks` con filtros (`status`, `priority`, `assignedTo`, `unassigned`, `tags`, `requirements`, `search`, `available`, `updatedSince`) |
| Detalle completo de una tarea | `pm_get_task` (acepta UUID o referencia como `R-015`; usa `include: ["timeline", "verifications", "future_notes"]` si necesitas secciones adicionales) |
| Elegir la siguiente tarea disponible | `pm_list_tasks` con `available: true`, `sort: "priority"`, `limit: 10` |
| Cambios recientes | `pm_list_tasks` con `updatedSince` |

- Los listados son compactos por defecto (sin descripciones ni notas). Pide `includeDescription: true` solo cuando haga falta y con `limit` bajo.
- Pagina con `offset` igual a `next_offset` mientras `has_more` sea `true`.
- Usa referencias legibles (`R-015`, `RQ-003`, `N-002`) cuando sean inequívocas, o UUIDs si varios proyectos comparten prefijo.
- No vuelvas a consultar datos que ya tienes en la conversación.

---

## 3. Identidad multisesión, reservas (leases) y 409 Stale Epoch

Varios agentes o sesiones pueden trabajar a la vez en el mismo proyecto (por ejemplo Backend, Frontend, Marketing o Auditoría).

1. **Registra una identidad clara antes de modificar tareas:** llama a `pm_agent_session` con `action: "register"`, un `sessionId` estable, `displayName`, `role`, `avatarColor` y `capabilities`. Si el usuario no indicó un rol y hay varios agentes en paralelo, pregunta brevemente qué nombre y rol mostrar; si una persona ya definió tu identidad desde MarQ, consérvala sin sobrescribirla.
2. **Adquiere reserva antes de editar:** llama a `pm_task_lock` con `action: "acquire"`, `taskId` y `sessionId`. Conserva `lease_id` y `fencing_token`. Los locks interrumpidos del mismo propietario se recuperan automáticamente en una sola llamada.
3. **Incluye el lease en escrituras y renueva en tareas largas:** envía `sessionId`, `leaseId` y `fencingToken` en `pm_update_task`, y renueva con `pm_task_lock` (`action: "renew"`) antes de que expire.
4. **Cierra y libera en una sola llamada:** pasa `status: "done"` (o `"review"`), `summary` y `releaseLease: true` a `pm_update_task`. En bloqueos, pasa `blockerDescription` y `releaseLease: true`. Libera siempre tus reservas con `pm_task_lock` (`action: "release"`) si abandonas una tarea y cierra sesiones temporales con `pm_agent_session` (`action: "close"`).

No requieren reserva: herramientas de lectura, `pm_create_tasks`, `pm_write_note` (`scope: "task"`) ni `pm_manage_schedule` (`action: "schedule_tasks"`) sobre tareas sin lock en `backlog` o `todo`.

- Si `pm_task_lock` indica que la tarea está ocupada por otra sesión (`owner_id`, `retry_after_seconds`), **no la fuerces ni reintentes en bucle**: pasa a otra tarea y menciónalo en el resumen.
- Ante `409 Stale Epoch`, `stale_lock` o `lock_expired`: vuelve a adquirir una sola vez y reintenta sin pisar cambios ajenos.
- Para revisar tus reservas abiertas en cualquier momento, llama a `pm_get_locks`.

---

## 4. Estados y reglas de evidencia

| Estado | Significado | Evidencia requerida |
|---|---|---|
| `backlog` | Idea o trabajo sin planificar | Ninguna |
| `todo` | Planificada y lista para empezar | Título concreto y criterio de aceptación |
| `in_progress` | En ejecución ahora mismo | Trabajo iniciado en esta sesión |
| `review` | Implementada, pendiente de validación | Cambios terminados, pendiente de tests, CI verde o revisión humana |
| `done` | Terminada y verificada | Tests pasando, build verificado, cambios integrados o confirmación del usuario |
| `blocked` | No puede avanzar | Causa concreta registrada con `pm_update_task` (`blockerDescription`) |

- **Nunca marques `done` sin verificación.** Usa `review` si falta validar o pasar CI obligatorio.
- Registra siempre los bloqueos con `blockerDescription` para notificar a las personas con la causa exacta.
- Mantén como máximo una o dos tareas propias en `in_progress` a la vez.
- Acompaña cada cambio de estado con una línea breve de evidencia (`summary` o `comment`).

---

## 5. Tareas, cronograma, etiquetas, requisitos, notas y MarQuicks

### Creación de tareas
- Busca antes con `pm_list_tasks` (`search`) para evitar duplicados.
- Usa `pm_create_tasks` para crear de 1 a 50 tareas en una única transacción atómica, enlazando dependencias internas con `tempId`, además de `tags`, `capabilities`, `requirements`, `estimatedHours` y fechas previstas (`plannedStart` / `plannedEnd`).
- Títulos en imperativo y descripciones en Markdown con criterios de aceptación verificables.

### Cronograma e hitos
- Consulta primero con `pm_get_schedule` (`includeMilestones: true`) para ver fechas, dependencias, conflictos, ruta crítica, atrasos y tareas sin planificar.
- Planifica en lote con `pm_manage_schedule` (`action: "schedule_tasks"`) usando fechas inclusivas `AAAA-MM-DD`. Las tareas sin lock en `backlog` o `todo` pueden agendarse directamente sin reserva previa.
- Gestiona hitos con `pm_manage_schedule` (`create_milestone`, `update_milestone`, `delete_milestone`).
- Respeta dependencias fin→inicio y evita ciclos. No reprogrames tareas de otras personas salvo petición expresa.

### Etiquetas y requisitos verificables
- **Etiquetas:** consulta las existentes con `pm_get_project` (`view: "tags"`) y reutilízalas. Pasar `tags` en `pm_update_task` sustituye la lista completa (máximo 10 por tarea).
- **Requisitos (`RQ-003`):** consúltalos con `pm_get_project` (`view: "requirements"`) y gestiónalos con `pm_manage_requirement`. Marca `met: true` solo tras verificación real; cerrar una tarea no marca automáticamente el requisito como cumplido.

### Notas de proyecto y anotaciones de tarea
- **Notas de proyecto (`N-003`):** capturan ideas, bugs, contexto o mejoras (`group`: `idea`, `bug`, `info`, `improvement`; `status`: `open`, `converted`, `archived`). Consúltalas con `pm_read_notes` (`scope: "project"`) y edítalas con `pm_write_note` (`scope: "project"`).
- Para detallar una nota en tareas concretas en una sola operación atómica, léela con `pm_read_notes` (`noteId`), propón el desglose y, tras aprobación, llama a `pm_create_tasks` con `noteId` y `markNoteConverted: true`.
- **Anotaciones de tarea:** usa `pm_read_notes` y `pm_write_note` con `scope: "task"` para decisiones técnicas, riesgos o prerrequisitos.

### Proyectos y MarQuicks
- Un **MarQuick** es un mini-proyecto ligero dependiente de un proyecto raíz (profundidad máxima 1) para iniciativas acotadas sin sobrecargar el tablero principal.
- Crear o editar proyectos y MarQuicks requiere permiso opt-in activado por un administrador del workspace. Si está desactivado (`TOOL_FORBIDDEN`), informa al usuario y no reintentes.
- Los agentes nunca pueden borrar proyectos, MarQuicks ni tareas, ni ascender un MarQuick a proyecto raíz.

### Preguntas, notificaciones y verificación CI
- Ante decisiones de producto o arquitectura, llama a `pm_ask_question` con opciones claras en lugar de suponer, y consulta respuestas con `pm_list_questions`.
- Registra tiempo real en `pm_update_task` (`logTimeMinutes`) solo cuando sea conocido o indicado por el usuario.
- Consulta alertas con `pm_get_notifications` y márcalas leídas con `pm_manage_notifications` (`action: "mark_read"`). Usa `broadcast` solo para alertas críticas.
- Incluye el código de referencia de la tarea (como `R-093`) en mensajes de commit y ramas para vincular automáticamente la verificación CI.

---

## 6. Flujos habituales por lenguaje natural

- **Sincronizar el tablero (`marq it` / `haz un marq`):** identifica el proyecto (`pm_get_project`), lee el resumen (`view: "brief"`) y tareas activas (`pm_list_tasks`), reúne evidencia real del trabajo hecho, aplica los cambios claros con reserva (`pm_task_lock` → `pm_update_task` con `releaseLease: true`) —preguntando una sola vez antes de crear más de 10 tareas o retroceder estados— y devuelve un informe breve.
- **Simulación sin escritura (`marq plan`):** realiza el análisis anterior y muestra la propuesta sin modificar nada.
- **Resumen (`marq status`):** consulta `pm_get_project` (`view: "brief"`) y `pm_get_locks`.
- **Siguiente tarea (`marq next`):** lista disponibles con `pm_list_tasks` (`available: true`, `sort: "priority"`), adquiere reserva con `pm_task_lock` y pásala a `in_progress`.
- **Detallar una nota (`marq detail N-003`):** lee la nota con `pm_read_notes`, propón las tareas y, al aprobarse, créalas atómicamente con `pm_create_tasks` (`noteId`, `markNoteConverted: true`) o crea un MarQuick con `pm_manage_project`.
- **Liberar reservas (`marq release`):** consulta `pm_get_locks` y libera cada reserva con `pm_task_lock` (`action: "release"`).

---

## 7. Errores frecuentes y seguridad

| Error | Qué hacer |
|---|---|
| `locked_by_other` | Salta a otra tarea e informa del propietario y tiempo de reintento |
| `409 Stale Epoch` / `lock_expired` / `stale_lock` | Vuelve a adquirir una vez con `pm_task_lock` y reintenta sin sobrescribir trabajo ajeno |
| `409 CI_VERIFICATION_REQUIRED` | Deja la tarea en `review`, revisa verificaciones con `pm_get_task` o consulta al usuario con `pm_ask_question` |
| `lock_required` | Adquiere reserva primero con `pm_task_lock` y reenvía con `leaseId` y `fencingToken` |
| `dependencies_unmet` | Completa antes las predecesoras o informa al usuario |
| `plan_limit_reached` / `plan_feature_unavailable` (402) | No reintentes ni busques atajos; informa al usuario del límite |
| `project_read_only` / `TOOL_FORBIDDEN` / `AGENT_PROJECT_DELETE_FORBIDDEN` (403) | Respeta el límite de permisos e informa con el motivo exacto |
| Error de autenticación o permisos (401 / 403) | Informa del mensaje exacto y detente |

Nunca escribas secretos, claves privadas ni tokens de acceso en tareas, notas, comentarios ni actualizaciones de proyecto.
