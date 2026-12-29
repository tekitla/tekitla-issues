# issues-service — contexto para agentes

## Qué es este servicio

Proyectos e issues de Tekitla (issue 002): proyectos dentro de un espacio de
trabajo (hoy, el personal de cada usuario) y sus issues, con estados
configurables por proyecto (cada uno de una categoría fija: por hacer, en
curso, hecho, descartado), orden manual por `rank`, etiquetas, comentarios e
historial (rebanada 3a), descartar con motivo (issue 011), búsqueda, filtros
y orden en la lista (012), color, límite WIP y columnas ocultas (013) y
actores, agentes, tokens por actor, asignado e importación (025, ADR 0009 del
repo docs), enlaces de solo lectura (009), sesiones de agentes que reporta
el recolector de herdr (026) e integración con GitHub y GitLab (016).

- **Contrato**: `issues.v1.IssueService` de `github.com/tekitla/tekitla-protos`
  (`gen/go/issues/v1`): proyectos, issues (`ListIssues`, `GetIssue`,
  `CreateIssue`, `MoveIssue`, `UpdateIssue`, `DiscardIssue`, `RestoreIssue`),
  estados (con `BatchUpdateStatuses`), etiquetas, `CreateComment`,
  `ListIssueEvents`, `ImportIssue`, `ImportIssueEvents`, `GetFlowMetrics` y
  `GetIssueFlowEfficiency`; `issues.v1.ActorService` (agentes y
  tokens), `issues.v1.AgentSessionService` (`ReportSessions`,
  `ListAgentSessions`, 026), `issues.v1.TokenAuthService` (`ResolveToken`,
  interno), `issues.v1.ShareLinkService` (gestión de enlaces de solo
  lectura) e `issues.v1.SharedProjectService` (lectura pública por el token
  de un enlace, 009). Los
  comentarios del `.proto` son la especificación.
- **Quién lo llama**: solo el `tekitla-gateway` (api-gateway), que autentica y
  propaga la identidad en la metadata gRPC `x-user-id` (además `x-roles` y
  `x-request-id`).
- **Identidad**: todo RPC exige `x-user-id` no vacío (si no, `UNAUTHENTICATED`),
  salvo `ResolveToken` y los tres de `SharedProjectService` (no la leen: el
  proyecto sale del enlace). La lee el adapter (`handler/identity.go`) y la pasa
  como parámetro explícito (`ownerUID`) a la capa de aplicación; el dominio no
  lee el context. Con un token de agente el gateway manda además
  `x-agent-id`: las escrituras reciben un `model.Author` (persona + agente,
  `requireAuthor`) y el historial guarda `actor_uid` = la persona y
  `agent_id` = el agente. Un `x-agent-id` que no es UUID → `UNAUTHENTICATED`;
  uno que no existe no escribe (FK). `ActorService` e `ImportIssue` rechazan
  a un agente (`PERMISSION_DENIED`, `requirePerson`).
- **Espacios de trabajo**: cada usuario tiene un espacio personal
  (`issues.workspaces`, uno por `owner_uid`) que se crea con su primer
  proyecto (`WorkspaceRepository.EnsurePersonal`, seguro con concurrencia); las
  lecturas no escriben (`GetPersonal`: sin espacio = sin proyectos). La capa de
  aplicación resuelve los espacios del usuario (`application/workspaces.go`) y
  los repos filtran por `workspace_id IN (...)`. Desde la rebanada 3 un espacio
  es un tenant de `accounts-service` (issue 005) y la lista llega del gateway.
- **Pertenencia**: todo se filtra por los espacios del usuario. Un proyecto
  ajeno responde `NOT_FOUND` (nunca `PERMISSION_DENIED`, para no revelar que
  existe). `IssueService` lo verifica con `ProjectRepository.GetByID` antes de
  tocar issues. `ListProjects` con un `workspace_id` ajeno devuelve la lista
  vacía; `CreateProject` en un espacio ajeno, `NOT_FOUND`. `workspace_id` no se
  valida como UUID (los ids de tenant pueden no serlo): uno desconocido es ajeno.

Reglas de negocio no obvias:

- Key del proyecto: 2–10 letras A-Z o dígitos, empieza con letra. Se recorta y
  se pasa a mayúsculas (`tk` → `TK`). Única por espacio: duplicada →
  `ALREADY_EXISTS` con reason `PROJECT_KEY_TAKEN`. Otro espacio puede usar la misma.
- Número de issue: correlativo por proyecto desde 1, no se reutiliza. Lo reserva
  `IssueRepository.Create` con `UPDATE projects SET next_issue_number = next_issue_number + 1
  ... RETURNING` en la misma transacción del `INSERT` (lock de fila: seguro con
  concurrencia).
- Issue nuevo: primer estado (por rank) de la categoría `TODO`; prioridad
  `UNSPECIFIED` se guarda como `MEDIUM`; `rank` al final del orden del
  proyecto (`model.RankAfter` del mayor rank, leído en la misma transacción con
  el lock de la fila del proyecto).
- Estados (`issues.statuses`): todo proyecto nace con cuatro, uno por categoría
  (`model.DefaultStatuses`); máximo 20; nombre único sin mayúsculas
  (`ALREADY_EXISTS`, reason `STATUS_NAME_TAKEN`); la categoría no cambia; no se
  borra el último de una categoría (`FAILED_PRECONDITION`, reason
  `LAST_STATUS_OF_CATEGORY`) ni uno con issues sin `move_to_status_id`
  (`STATUS_HAS_ISSUES`). `issues.state` es siempre la categoría de
  `issues.status_id`: lo asegura la FK compuesta `(status_id, project_id,
  state)` → `statuses (id, project_id, category)`.
- `MoveIssue`: `status_id` manda; con solo `state` va al primer estado de esa
  categoría, o no cambia si el issue ya está en ella. Reordenar
  (`after_number`/`before_number`): el rank sale entre el vecino y la clave
  contigua de **todo** el proyecto (`placeRank`), así nunca choca con un issue
  de otra columna; vecinos que no están en la columna destino o fuera de orden
  → `FAILED_PRECONDITION` (reason `STALE_ORDER`). Toma el lock del proyecto.
- Historial (`issues.issue_events`): toda escritura de un issue registra su
  evento en la misma transacción (creado, estado, título, descripción,
  prioridad, etiquetas, comentario); reordenar no. Se lista por
  `(created_at, seq)` (036: un evento importado aparece en su fecha; el
  cursor lleva las dos columnas y uno de v0.5 es `INVALID_ARGUMENT`).
  El JSONB `data` guarda los nombres de estados y etiquetas al momento del
  cambio (DTOs en `event_repo.go`: solo agregar campos). `source` (036):
  `live`, `import_history`, `import_file` o `import_sync`; NULL = LIVE (los
  anteriores a `000006`). Todo evento nuevo lleva su fuente explícita.
- `CreateIssue` con `status_id` (033): nace en ese estado, al final del
  orden. Uno de otro proyecto o que no es UUID: `STATUS_NOT_IN_PROJECT`;
  uno CANCELED: `CANCELED_STATUS` (descartar pide motivo). El evento
  `created` guarda `{to_id, to_name, to_category}` (los anteriores y los de
  ImportIssue, `{}`).
- Etiquetas: máximo 100 por proyecto y 20 por issue; nombre único sin
  mayúsculas (`LABEL_NAME_TAKEN`); borrar una la quita de los issues sin evento.
  `counts_as_value` (036, `000007`): la etiqueta cuenta como valor en las métricas de
  flujo; la ponen `CreateLabel`/`UpdateLabel`, el importador no la toca.
- `GetFlowMetrics` (036): el cálculo es puro (`model.ComputeFlowMetrics`,
  `model/flow.go`) sobre lo que lee `FlowRepository.ListFlowIssues` (tres
  consultas por proyecto, en memoria). Reglas (el comentario de
  `flow_metrics.proto` es la especificación):
  - Línea de tiempo por issue con los cambios de categoría en orden
    `(created_at, seq)`; solo cuenta el destino, y una transición a la
    categoría actual no hace nada. `import_sync` cuenta solo si es posterior
    al último evento `import_history`/`import_file` del issue (o si no tiene
    ninguno). La categoría inicial es la del alta si es `live` y la guardó
    (033: `CreateIssue` con `status_id`; la entrada tiene fecha); si no, el
    origen de la primera transición, y sin transiciones, la actual. Dos
    entradas con la misma fecha van por orden.
  - Terminado: la última entrada a DONE de la semana, si sigue en DONE al
    final. Lead time: del alta a esa entrada; cycle time: de la primera
    entrada a IN_PROGRESS. Sobre todo lo hecho; las etiquetas de valor solo
    separan `closed_value` de `closed_other` (decisión de Victor,
    2026-11-13). En DONE desde el alta sin transición: `done_without_dates`,
    salvo un alta en vivo en DONE (033): cuenta como cerrado esa semana, sin
    lead ni cycle time (decisión de Victor, 2026-11-17).
  - Semanas de lunes 00:00 en `time_zone` (por defecto
    `America/Mexico_City`; `time/tzdata` embebido en `cli/main.go`).
    Período por defecto 12 semanas, máximo 104; un `to` futuro se toma como
    ahora. Reasons: `INVALID_PERIOD` (también un Timestamp fuera de rango),
    `PERIOD_TOO_LONG`, `INVALID_TIME_ZONE`, `UNKNOWN_LABEL`,
    `INVALID_STALE_AFTER_DAYS` e `INVALID_STALE_LIMIT`. Con `label_ids`, las
    tres consultas se limitan a esos issues.
  - Estancados: en IN_PROGRESS en `to` sin actividad hace
    `stale_after_days` (30); los `import_sync` que no cuentan como transición
    no son actividad (el backfill dejó los de RND con la fecha de la corrida).
  - Confianza: `RECORDED` si todo es en vivo, `APPROXIMATE` si algo es
    importado.
- Eficiencia del flujo, cola humana y señal de contratación (036 parte 3,
  `000011`; el comentario de `FlowEfficiency`, `HumanQueue` y `HiringSignal`
  en `flow_metrics.proto` es la especificación). Cálculo puro en
  `model/session_flow.go` sobre `FlowRepository.ListSessionTracks`:
  - Historia: `ReportSessions` escribe `issues.agent_session_transitions`
    (`model.PlanTransitions`, en la misma transacción): alta o reapertura,
    cambio de estado, espera, motivo o issue; una sesión sin historia (de
    antes de `000011`) recibe una fila de base en su primer reporte; un hueco
    de más de `SESSION_STALL_AFTER` deja una fila `unreported` en el último
    reporte; una que termina, `ended`. Los latidos no escriben.
  - Tramos por issue (`model.IssueSegments`): tiempo de reloj, en cada
    instante el estado de mayor prioridad entre sus sesiones (trabajando >
    espera a una persona > bloqueado > en revisión > en reposo). Espera a
    una persona: `waiting_on` `person`, o `waiting_ok` sin espera. El último
    tramo de una sesión llega a ahora, o a su último reporte si no reporta
    hace más del umbral. Cuentan las sesiones de cualquier persona,
    ligadas a issues que existen (y con el filtro de etiquetas).
  - Cola humana: una espera termina con respuesta si el issue pasa a otro
    estado sin hueco; cortada por un hueco no es respuesta.
  - Semanas que terminan antes de la primera transición del proyecto:
    sin `efficiency` ni `human_queue`.
  - Señal: las 8 semanas completas antes de `to` (`model.SignalBounds`), con
    sus WIP y cerrados de `ComputeFlowMetrics` y la eficiencia de los
    tramos. Umbrales en constantes de `session_flow.go`.
  - `GetIssueFlowEfficiency`: issue inexistente → `NOT_FOUND`; sin `from`,
    desde el alta; sin historia en el período, la respuesta va vacía.
- Actores (025): una persona por uid (`issues.actors.user_uid` único), creada
  la primera vez que hace falta (`ActorRepository.EnsurePerson`, `ON CONFLICT
  DO NOTHING`); su `display_name` es vacío (el servicio no conoce nombres).
  Un agente cuelga de una persona (`owner_actor_id`) con `tool`; nombre único
  sin mayúsculas entre los no revocados del dueño (`AGENT_NAME_TAKEN`).
  Solo la persona crea agentes para sí (otro dueño → `PERMISSION_DENIED`) y
  revoca a sí misma o a sus agentes; un actor o token ajeno → `NOT_FOUND`.
  Revocar a una persona revoca a sus agentes (misma transacción); una persona
  revocada no crea agentes ni tokens (`FAILED_PRECONDITION`
  `ACTOR_REVOKED`). No hay revocación por admin: se hace en la base
  (runbook de la allowlist en el repo docs).
- Tokens (025): `tka_` + 32 bytes de `crypto/rand` en base64url; se guarda
  solo el SHA-256 (`issues.tokens.token_hash`) y el secreto sale una sola vez
  en `CreateTokenResponse`. Scopes `issues:read`/`issues:write` (enum, sin
  repetidos, en orden del enum), vencimiento obligatorio (30 días por
  defecto, 90 como máximo: `model.TokenExpiry`). `ResolveToken` es un solo
  `UPDATE … FROM … RETURNING` que exige token sin revocar ni vencer y actor y
  dueño sin revocar, y marca `last_used_at`; cualquier falla →
  `UNAUTHENTICATED` sin detalle (un error de la base sale como error, para
  que el gateway responda 503 y no 401). Revocar un actor no cambia el
  `revoked_at` de sus tokens: dejan de valer porque `ResolveToken` mira la
  cadena. El interceptor nunca loguea el payload de `ResolveToken` ni de
  `CreateToken` (ni con `DEBUG`).
- Enlaces de solo lectura (009, plan en el repo docs): `tks_` + 32 bytes
  de `crypto/rand` en base64url; se guarda solo el SHA-256
  (`issues.share_links.token_hash`) y el token sale una sola vez en
  `CreateShareLinkResponse`. Alcance `plan` o `panel` (no cambia),
  vencimiento de 7, 30 o 90 días o sin vencimiento (`model.ShareLinkExpiry`),
  nota de 1 a 80 y `owner_display_name` de 0 a 40. Solo el dueño del
  proyecto los gestiona (`projectGuard`; un agente → `PERMISSION_DENIED`);
  un enlace de otro proyecto → `NOT_FOUND`. Tope de 20 activos por proyecto
  (`FAILED_PRECONDITION` `SHARE_LINK_LIMIT`), contado con el lock del
  proyecto. Revocar no se deshace. La lectura pública
  (`ShareLinkService.resolve`): un token mal formado no toca la base; mal
  formado, desconocido, vencido o revocado → el mismo `NOT_FOUND` sin
  detalle; un error de la base sale como error (5xx, no 404). El enlace vale
  mientras el proyecto siga en un espacio de quien lo creó
  (`created_by_uid`). Sin caché: revocar corta el siguiente request.
  `last_used_at` se marca como mucho una vez por minuto, a mejor esfuerzo
  (si esa escritura falla, la lectura sigue). Las respuestas son mensajes `Shared*` armados campo por
  campo (`mapper/share_link_mapper.go`), sin ids internos, uids ni
  descartados (ni sus estados `CANCELED`). Con `plan`: sin descripción, solo
  `waiting_note` (`model.WaitingNote`, la misma regla que `waitingNote` del
  panel, CU-039-10) y `GetSharedIssue` → `NOT_FOUND`. El asignado persona
  se muestra con `owner_display_name` si es quien creó el enlace; si no, sin
  nombre. `TestSharedMessages_ClosedFieldList` fija los campos de los
  mensajes públicos. El interceptor nunca loguea el payload de
  `CreateShareLink` ni de las lecturas públicas.
- Asignado (025): `issues.assignee_actor_id` nullable; asignar exige un
  actor visible (la persona o uno de sus agentes) y no revocado (si no,
  `INVALID_ARGUMENT`); puede quedar asignado a uno revocado. Evento
  `assignee_changed` con los nombres al momento. `ListIssues` filtra por
  `assignee_actor_ids` O `unassigned`; un id que no es UUID no trae nada; el
  filtro entra en la huella del cursor solo si se usa (los cursores de v0.4
  siguen valiendo).
- Sesiones de agentes (026, `000009`; el comentario de
  `agent_session_service.proto` es la especificación):
  - `ReportSessions` reemplaza las sesiones de una máquina (persona,
    `source`, `machine`): idempotente por `external_id` (clave única), en una
    transacción con advisory lock por máquina (`AgentSessionRepository.Report`
    llama a `model.PlanReport` con lo guardado). Las que no vienen pasan a
    `ended`; una `ended` que vuelve se reabre. `status_changed_at` cambia
    solo si cambia el estado. Solo una persona (`x-agent-id` →
    `PERMISSION_DENIED`); el permiso `sessions:write` lo exige el gateway.
  - Con `working` (o `ended`) `waiting_on` se guarda `none` (CHECK
    `agent_sessions_waiting_free_chk`). `cwd_rel` relativo: absoluto o con
    `..` → `INVALID_ARGUMENT` (`model.NormalizeCwdRel`).
  - Agente: uno por herramienta y máquina, «Claude Code PC-01»
    (`model.AgentNameForSession`), buscado por dueño, herramienta y nombre
    (`FindAgent`) y creado si no hay. Revocado → sus sesiones se rechazan
    (`rejected`, `saved: false`) hasta que la persona cree otro con ese nombre.
  - `project_key` desconocida → se guarda sin issue y sale en `rejected`
    con `saved: true`.
  - «Colgado» (`STALLED`) no se guarda: `working` con `last_seen_at` más
    viejo que `SESSION_STALL_AFTER` (10 min). «Activa» = no `ended` y con
    reporte en las últimas 24 h (`model.SessionActiveWindow`).
  - `Issue.sessions`: `IssueHandler.attachSessions` (una consulta por
    respuesta, índice parcial `agent_sessions_issue_idx`) con
    `model.SummarizeSessions`; la lista (hasta 5) solo en `GetIssue`. Cuenta
    las sesiones de cualquier persona del proyecto.
  - `waiting_reason` (036, `000011`): `review`, `testing`, `decision`,
    `deploy` o vacío; se guarda vacío sin espera (`waiting_on` `none` y estado distinto de `waiting_ok`; CHECK
    `agent_sessions_waiting_reason_none_chk`).
  - Recolector local en `tools/herdr-collector` (ver su `README.md`).
- Integración con GitHub y GitLab (016, `000010`; plan en el repo docs, el
  comentario de `integrations.proto` es la especificación):
  - `RepositoryService` (conexiones, repos, links): solo el dueño del
    proyecto (`projectGuard`); un agente solo lee links (`ListIssueLinks`).
    `WebhookService.ReceiveWebhook` es interno (lo llama el handler de
    webhooks del gateway) y no lee `x-user-id`.
  - Código del proveedor en `app/integrations/github` (JWT de la App,
    tokens de instalación en memoria, firma HMAC en tiempo constante,
    parseo con structs mínimos). Solo habla con `api.github.com`, sin
    redirecciones, 10 s y 5 MiB. GitHub se enciende con `GITHUB_APP_ID`,
    `GITHUB_APP_SLUG`, `GITHUB_APP_PRIVATE_KEY` (PEM en base64) y
    `GITHUB_WEBHOOK_SECRET`; sin ninguna, apagado; incompletas, el servicio
    no arranca. GitLab todavía no (`GITLAB_NOT_ENABLED`; plan §3.2).
  - Ligado: `<CLAVE>-<n>` (clave del proyecto del repo) o `issue-<n>` en la
    rama, `<CLAVE>-<n>` en título o descripción del PR
    (`model.BranchIssueRefs`, `TextIssueRefs`). Un número que no existe no
    liga ni falla. Link único por `(issue, repo, rama)`; quitarlo lo
    suprime (un evento nuevo no lo recrea, `LinkIssue` sí). 20 por issue.
  - Webhooks: firma → id de entrega → repo conectado (si no, `IGNORED`) →
    `Process`: transacción con advisory lock por repo, entrega en
    `webhook_deliveries` (repetida → `DUPLICATE` sin tocar nada; se borran
    las de más de 30 días) y los cambios. Un PR más viejo que lo guardado
    (`pr_updated_at`) no lo pisa; un push nuevo cambia el head y resetea el
    CI; `ci_status` es el agregado de `ci_suites` (un fallido gana).
  - Nunca mueve issues (las automatizaciones del ADR 0008 son la parte 2).
  - Ningún secreto en la base ni en respuestas: `credential_ref` es el
    nombre de una variable `TEKITLA_GITLAB_TOKEN_*`, el secreto `tkw_` se
    guarda hasheado. `ReceiveWebhook` y `ConnectOrganization` no se loguean
    con payload. `make test-pg` prueba el repo contra Postgres 16 real.
- `ImportIssue` (025): idempotente por `source_key` (única por proyecto),
  con el lock del proyecto. Crea con el número del origen
  (`ISSUE_NUMBER_TAKEN` si ya es de otro) y deja `next_issue_number` mayor;
  actualiza pisando título, descripción, prioridad y categoría (al primer
  estado de la categoría; salir de `CANCELED` borra el motivo), y solo las
  etiquetas que puso el importador (`issue_labels.imported`): las puestas a
  mano no se tocan (decisión de Victor, plan del 025). Número distinto del
  guardado → `IMPORT_NUMBER_MISMATCH`. Sin cambios no escribe
  (`UNCHANGED`). Sus eventos van con fuente `import_sync` y el «creado» con
  el `created_at` del issue (036). `override_created_at` corrige el alta de
  un issue existente (y la fecha de su «creado»), sin evento; si quedaría
  después de un evento importado → `IMPORT_EVENTS_BEFORE_CREATED`. El
  importador está en `tools/import-round`: Round y, con
  `-formato template-docs`, los repos de docs con template-docs (035; ver su
  `README.md`).
- `ImportIssueEvents` (036): historial con fecha del origen para un issue
  importado (por `source_key`, `NOT_FOUND` si no hay), solo de una persona.
  Idempotente por `(issue_id, source_ref)` (índice único parcial de
  `000006`): lo que ya está se omite, o se reescribe con `overwrite`. Con el
  lock del issue; un evento anterior al `created_at` del issue →
  `INVALID_ARGUMENT` sin escribir nada. Solo escribe historial: el estado
  actual lo maneja `ImportIssue`. Lo usa `tools/import-round -historico`.
- `rank`: *fractional indexing* (`model/rank.go`, port de `fractional-indexing`
  de rocicorp): base 62, se compara byte a byte (columna `COLLATE "C"`), entre
  dos claves siempre hay otra (`model.RankBetween`, para reordenar en la
  rebanada 3). Agregar al final da `a0`, `a1`, …, `az`, `b00`.
- Descartar (011): «descartado» = estar en un estado `CANCELED`, con o sin
  motivo. `DiscardIssue` lo pasa al estado `CANCELED` pedido (o al primero),
  conserva el rank y guarda `discard_reason`, `discarded_by` y `discarded_at`
  (las tres o ninguna, y solo en `canceled`: CHECKs de `000004`); ya
  descartado → `FAILED_PRECONDITION` `ISSUE_ALREADY_DISCARDED`.
  `RestoreIssue` lo pasa al primer estado `TODO`, al final de esa columna
  (`rankAtColumnEnd`); no descartado → `ISSUE_NOT_DISCARDED`. El motivo se
  mantiene entre estados `CANCELED` y se borra cuando el issue sale de
  `CANCELED` por cualquier vía (`MoveIssue`, `DeleteStatus`, el batch:
  `clearDiscard`). Eventos `discarded` (con motivo) y `restored`; descartar con
  `MoveIssue` deja un `status_changed`.
- Lista (012): filtros con Y entre sí y O dentro de cada lista; `state` y
  `states` juntos, `UNSPECIFIED` en una lista o un `status_id`/`label_id` de
  otro proyecto → `INVALID_ARGUMENT`. `query` (hasta 200 runas) busca en el
  título sin mayúsculas ni acentos con `issues.search_fold` (SQL de `000004`,
  `translate` + `lower`, sin extensiones) y LIKE escapado; si es un número
  (`12`) o una clave del proyecto (`TK-12`, la key sin mayúsculas) trae
  también ese issue (`model.ParseIssueSearch`). Orden `rank`, `updated_at
  DESC` o `priority DESC`, siempre con `rank` de desempate. Con
  `updated_at`, un issue que cambia entre dos páginas salta adelante del
  cursor y no aparece en las siguientes (keyset sobre una columna que se
  mueve): el panel recarga desde la primera página. El cursor lleva
  la huella de filtros y orden (`issueFilterFingerprint`): usarlo con otros →
  `INVALID_ARGUMENT`.
- Estados (013): `color` (mismo enum que las etiquetas; `UNSPECIFIED` = el
  de la categoría, `model.DefaultStatusColor`), `wip_limit` (0 = sin límite,
  negativo `INVALID_ARGUMENT`; pasarse no bloquea nada) y `hidden` (los
  `CANCELED` nacen ocultos). `BatchUpdateStatuses` es declarativo: lo valida
  `model.PlanStatusBatch` contra los estados actuales (un estado que no está
  ni en `statuses` ni en `deletions` → `FAILED_PRECONDITION`
  `STALE_STATUSES`) y el repo lo guarda con el lock del proyecto, con nombres
  y ranks provisorios para no chocar con los índices únicos a mitad del
  cambio. Ranks nuevos por posición (`a0`, `a1`, …). Sin control de versión:
  pisa lo guardado. Es declarativo también para los nuevos: `hidden` es el
  que viene (un `CANCELED` nuevo con `hidden: false` queda visible); el
  default «CANCELED nace oculto» es de `CreateStatus` sin `hidden`.
- `MoveIssue` sin `status_id` y con estado `UNSPECIFIED` (o desconocido) →
  `INVALID_ARGUMENT`; un `status_id` de otro proyecto también. Un valor de
  enum desconocido en el filtro de `ListIssues` también.
- `CANCELED` (`canceled` en la base) es un estado más: `MoveIssue` lo acepta y
  `ListIssues` sin filtro lo incluye (el panel lo oculta).
- Orden: proyectos por `name, id`; issues por `rank` (único por proyecto) por
  default. Un cursor de `v0.1` (por prioridad) o de `v0.3` (sin huella)
  responde `INVALID_ARGUMENT`.

Microservicio Go gRPC, interno (Coolify, sin puerto publicado), Postgres en el
schema `issues`, puerto `5000`. Generado desde la plantilla
Copier `go-grpc-service` (`.copier-answers.yml`; actualizar con `copier update`).

## Arquitectura (hexagonal)

```
adapters → application → domain ← infra
                         (ports)
```

| Capa | Path | Regla |
|---|---|---|
| Modelos | `app/domain/model/` | Go puro: sin tags GORM ni tipos proto |
| Ports | `app/domain/port/` | Interfaces de repositorio/clientes |
| Errores | `app/domain/errors/` | `package errors`, importar como `domainerrors` |
| Use cases | `app/application/` | Solo dependen de ports |
| Handlers | `app/adapters/grpc/handler/` | Embeben `Unimplemented…Server`; finos |
| Mappers | `app/adapters/grpc/mapper/` | Única frontera proto ↔ dominio |
| Interceptor | `app/adapters/grpc/interceptor/` | Logging gRPC (con `request_id` y `user_id` de la metadata) |
| Repos | `app/infra/postgres/` | Rows unexported + `TableName()` con schema |
| Wiring | `app/infra/bootstrap/`, `app/infra/config/` | Config (env) + logger + DB |
| Telemetría | `app/infra/telemetry/` | Zap + banner |
| Entry point | `cli/main.go` | Solo wiring + ciclo de vida |

Contrato gRPC: repo de protos `github.com/tekitla/tekitla-protos` (ver
"Protos"); handler único `IssueHandler`. Además registra
`grpc.health.v1` (probes de Cloud Run y `<binario> healthcheck` de docker
compose, ver `cli/healthcheck.go`) y reflection fuera de prod.

## Errores

- Toda capa devuelve `*domainerrors.DomainError` vía los 9 constructores
  (`NotFoundError`, `ConflictError`, `ValidationError`, `UnauthorizedError`,
  `PermissionDeniedError`, `FailedPreconditionError`, `InternalError`,
  `ServiceUnavailableError`, `RateLimitExceededError`), firma `(msg, details)`.
- Error de Go inesperado: `domainerrors.InternalError("failed to X", map[string]any{"cause": err.Error()})`.
- Nada de `fmt.Errorf("…%w", sentinel)` para errores de negocio.
- Handlers: `return nil, domainerrors.MapToGRPC(err, h.logger)`. Adjunta
  `google.rpc.ErrorInfo` (Reason/Domain/Metadata); errores no-dominio salen como
  `Internal` sin filtrar detalles.
- Si el cliente necesita distinguir dos errores con el mismo código: `.WithReason("UPPER_SNAKE")`.
- Repos: `translateError` (`app/infra/postgres/errors.go`) mapea
  `gorm.ErrRecordNotFound` → NotFound, PG `23505` → Conflict, resto → Internal.
- Tests: `domainerrors.IsNotFound/IsConflict/IsValidation/IsFailedPrecondition/IsInternal`.

## Tests

- Solo stdlib `testing`. **Nada** de testify, gomock ni mockery.
- Mocks = structs con campos `func` opcionales (`app/application/mocks_test.go`);
  método sin setear → zero values.
- Un `<servicio>_test.go` por service: caso feliz + validaciones + propagación
  de errores del repo.
- Handlers: un test de punta a punta con `bufconn` y repos en memoria alcanza
  (ver `issue_handler_test.go`: identidad, pertenencia y mapeo de errores).
- Repos contra Postgres real: los tests `*_Postgres` de `app/infra/postgres`
  (base con `pgTestDB`, que aplica las migraciones una vez) se saltan sin
  `TEKITLA_PG_TEST_URL`. En local, `make test-pg` levanta un Postgres
  descartable; en el CI, el job `test` tiene un service. Todo SQL propio
  (Raw, listas, arreglos) lleva uno: con repos en memoria, el SQL no se
  prueba (incidente del 2026-11-20: `ARRAY[?]::uuid[]` con varias sesiones
  dio 500 en `ReportSessions`). Lo demás se prueba levantando `make up` y
  pegándole con `grpcurl` (ver "Comandos").
- Migraciones: `make test-migrations` (`scripts/test_migrations.sh`) aplica
  todas contra un Postgres 16 descartable en docker, carga datos de la versión
  anterior antes de cada backfill, verifica el backfill y las restricciones, y
  prueba down → up de la última. Una migración nueva suma ahí sus
  verificaciones.

## Datos

- PK **UUID** por default, generada en el service (`uuid.NewString()`). PK de
  texto solo si el proto la expone como identificador estable del cliente (y
  entonces upsert con `clause.OnConflict`).
- Paginación keyset con cursor opaco (`cursor.go`: JSON + base64 URL-safe, un
  struct por listado con las columnas de su `ORDER BY` + `id`): pedir `limit+1`
  para `has_next`. Default 50 / máximo 100 en `application/common.go`.
  Cursor mal formado → `INVALID_ARGUMENT`.
- Tablas: `issues.workspaces` (único `owner_uid`), `issues.projects` (FK al
  espacio, único `workspace_id, key`; `next_issue_number`), `issues.issues` (FK
  al proyecto y a su estado, únicos `project_id, number` y `project_id, rank`;
  `state` texto `todo|in_progress|done|canceled` y `priority` 1..4, ambos con
  `CHECK`; `rank` `TEXT COLLATE "C"`; `discard_*` del descarte),
  `issues.statuses` (`color` 1..7, `wip_limit` ≥ 0, `hidden`), `issues.labels`,
  `issues.issue_labels` (`imported`), `issues.comments`, `issues.issue_events`
  (`agent_id`), `issues.actors`, `issues.tokens` (solo el hash; scopes
  `issues:read`, `issues:write` y `sessions:write`), `issues.share_links`
  (solo el hash), `issues.agent_sessions` e
  `issues.agent_session_transitions` (historia, PK `session_id, seq`).
  Timestamps
  truncados a microsegundos en el repo (`dbNow`).
- JSONB: DTOs unexported separados del dominio + `encoding/json`.
- Migraciones en `migrations/NNNNNN_desc.{up,down}.sql`, aplicadas a mano
  (`DATABASE_URL=... scripts/apply_migration.sh <qa|prod> <migración>`).
  `000001` crea el schema, `000002` las tablas de la rebanada 1 y `000003` las
  de la 3a con backfill (estados de cada proyecto, `status_id` de cada issue y
  el evento «creado»), y `000004` las de 011 a 013 (descarte, `search_fold`,
  índices de los órdenes, color/WIP/visibilidad con backfill por categoría) y
  `000005` las del 025 (actores, tokens, asignado, clave de origen,
  `agent_id` y `imported`; solo columnas nullable salvo `imported`, con
  `DEFAULT false`, que es lo que son todas las etiquetas existentes) y
  `000006` las del 036 (`source` y `source_ref` en `issue_events`, sin
  DEFAULT, e índice `(issue_id, created_at, seq)`) y `000007` la del 036
  parte 2 (`labels.counts_as_value`, `NOT NULL DEFAULT false`: ninguna etiqueta
  existente es de valor), `000008` la del 009 (`share_links`, tabla nueva)
  y `000009` la del 026 (`agent_sessions` y `sessions:write` en el CHECK de
  `tokens.scopes`) y `000011` la del 036 parte 3
  (`agent_session_transitions` y `agent_sessions.waiting_reason`, `NOT NULL
  DEFAULT ''`: ninguna sesión tenía motivo; `000010` es del 016). Marcar `import_sync` los
  eventos viejos de ImportIssue de un proyecto espejo (y alinear su
  «creado» con el alta) es aparte y revisable:
  `scripts/backfill_import_sync.sh <qa|prod> <uid> <clave> [--apply]` (sin
  `--apply` solo muestra). El `docker-compose.yml` local las aplica
  solo al crear el volumen (`docker compose down -v` para empezar de cero).
- Copiar los datos del servicio entre dos Postgres (con verificación de filas):
  `scripts/migrate_db.sh SRC_URL DST_URL` (dry-run; `--apply` para ejecutar).

## Comandos

```bash
cp .env.example .env.dev      # una vez; completar DATABASE_URL
make up / make down           # Postgres 16 + servicio con docker compose
docker compose up -d --wait postgres   # solo la base, para `make run`
make run                      # levanta el servicio (lee .env.dev)
make test                     # go test ./... -count=1
make test-migrations          # migraciones + backfill contra un Postgres descartable (Git Bash: MSYS_NO_PATHCONV=1)
make lint                     # gofmt + go vet (+ golangci-lint si está)
make vuln                     # govulncheck (también corre en el CI)
make build                    # bin/issues-service
go mod tidy                   # después de tocar imports
make workspace / workspace-off  # co-desarrollar con un checkout local de los protos
go run ./tools/import-round -dry-run   # importador de Round: solo lee y reporta
go run ./tools/import-round -user <uid> -addr localhost:5000 -create-project   # importa a RND
go run ./tools/import-round -formato template-docs -dir <repo de docs> -dry-run   # TK o VR según el repo; -project cambia la clave
go run ./tools/import-round -historico -dry-run [-detalle]   # histórico de estados de Round desde git (036)
go run ./tools/import-round -historico -user <uid> -addr localhost:5000   # lo carga con ImportIssueEvents (idempotente)
go run ./tools/herdr-collector -dry-run -once -root C:\dev -projects round=RND,tekitla=TK   # sesiones de herdr (026), sin mandar
grpcurl -plaintext localhost:5000 list   # con reflection (no prod)
grpcurl -plaintext -H 'x-user-id: u1' -d '{"key":"TK","name":"Tekitla"}'   localhost:5000 issues.v1.IssueService/CreateProject
# sin grpcurl local: docker run --rm --network issues-service_default #   fullstorydev/grpcurl:v1.9.3 -plaintext app:5000 list
```

## Deploy

Configuración 12-factor: todo sale de variables de entorno (`app/infra/config`)
y son **las mismas** en todos los destinos (`APP_ENV`, `SERVICE_ENV`, `DEBUG`, `SESSION_STALL_AFTER`,
`LOG_LEVEL`, `GRPC_PORT`, `DATABASE_URL`, `OTEL_*`). Una variable nueva se
agrega en `.env.example`, `docker-compose.yml` y `docker-compose.coolify.yml` (+ panel de Coolify).

Por tag de git vía GitHub Actions (`.github/workflows/`) → GHCR
→ API de Coolify v4, que redespliega `docker-compose.coolify.yml` en el VPS:

```bash
git tag qa-v0.1.0   && git push origin qa-v0.1.0     # QA, automático
git tag prod-v0.1.0 && git push origin prod-v0.1.0   # prod, automático salvo migraciones
```

- La imagen se publica con el tag inmutable (`qa-v0.1.0`) y uno móvil (`qa`/`prod`);
  el recurso de Coolify usa `IMAGE_TAG=qa|prod`.
- Base: el Postgres **compartido** de Coolify (proyecto `databases`, Postgres 18,
  uno por entorno), con base y usuario `tekitla_issues`. El compose de Coolify
  no levanta Postgres; `DATABASE_URL` apunta al UUID del recurso de Postgres por
  la red predefinida `coolify`. El `docker-compose.yml` local sí trae el suyo.
- `000003` no es compatible con el binario anterior (exige `status_id` y estados
  por proyecto) y `000004` tampoco (estados sin DEFAULT de color, WIP y
  visibilidad): se aplica y se despliega la imagen nueva en seguida, sin
  tráfico de por medio. `000005` sí es compatible con el binario de v0.4: se
  puede aplicar antes del deploy. `000006` es compatible con el binario de
  v0.5 y **tiene que** aplicarse antes del deploy de la imagen que la usa
  (escribe `source`). `000007` es compatible con el binario de v0.4 (el
  DEFAULT cubre sus INSERT) y también va antes del deploy (la imagen nueva
  lee `labels.counts_as_value`). `000008` es compatible con cualquier
  binario anterior (solo crea una tabla) y va antes del deploy de la imagen
  que la usa. `000009` es compatible con el binario de v0.9 (tabla nueva) y
  también va antes del deploy de la imagen que la usa. `000011` es
  compatible con el binario de `prod-v0.8.0` (tabla nueva y una columna con
  DEFAULT) y va antes del deploy de la imagen que la usa. Sin backfill: la
  eficiencia se mide desde ese deploy.
- Release con cambios en `migrations/`: la guarda de prod bloquea. Aplicar el
  SQL por túnel SSH (`scripts/apply_migration.sh prod <migración> --apply`) y
  lanzar el override.
- Rollback: `IMAGE_TAG=<tag inmutable anterior>` en el panel de Coolify + Redeploy.
- Setup de una vez (recurso, variables, backups a S3, gRPC detrás de Traefik):
  `docs/deploy.md`. Mudar a Cloud Run: `docs/migrar-a-cloud-run.md`.
- Los comandos con credenciales o confirmación (`apply_migration.sh prod --apply`,
  `migrate_db.sh --apply`, cambios en el panel de Coolify) los corre una persona.

## Protos

Repo de protos: `github.com/tekitla/tekitla-protos`, hoy en `v0.12.0`
(`go.mod`). Paquete Go `github.com/tekitla/tekitla-protos/gen/go/issues/v1`
(alias `issuesv1`), usado solo en `handler/`, `mapper/` y `cli/main.go`.

- Versión nueva del contrato: `go get github.com/tekitla/tekitla-protos@vX.Y.Z`
  + `go mod tidy`; implementar los RPCs nuevos en `IssueHandler` (el embed de
  `Unimplemented…` los deja en `UNIMPLEMENTED` mientras tanto).
- Co-desarrollo con un checkout local de los protos: `make workspace`
  (`go.work`, fuera del repo) / `make workspace-off`.

## Reglas duras

1. El dominio nunca importa proto ni GORM. La frontera la cruzan los mappers/repos.
2. Nada de librerías de mocking.
3. Proto-first: antes de implementar, leer el `.proto` y reportar el delta con el código.
4. Release con cambio de contrato: protos → clientes (gateway) → este micro.
5. **Secretos**: nunca al repo (`.env*`, claves, cuentas de servicio); gitleaks los busca en cada commit (`pre-commit install`) y en el CI, y uno filtrado se rota primero (`SECURITY.md`). Título del MR/PR: `feat(issue-<n>): …` (salvo `chore(deps)`).
