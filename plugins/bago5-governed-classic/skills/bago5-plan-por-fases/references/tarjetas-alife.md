# Plan/Fase v1 — compatibilidad heredada y trazabilidad v2

**Contrato candidato:** [Contrato de trazabilidad v2](contrato-alife-v2.md) (`MV-TRACE-002`, v2.0.0). **NO ACTIVO** en el servidor actual. Consultar el contrato y su [esquema de trazabilidad v2](../schemas/traceability-v2.schema.json) antes de definir un plan independiente.

**Separación obligatoria:** objetivo = resultado; plan = procedimiento textual completo, versionado e independiente; fase = etapa dentro del plan; trabajo = unidad verificable. Un objetivo puede contener varios planes. No crear una pantalla independiente de planes; mostrarlos bajo cada objetivo. **No afirmar que el MCP v1 soporta entidades plan, ejecución, evidencia, verificación o aceptación.**

## Compatibilidad de guardado

Comprobar la firma real de lectura y escritura. En v1, `goal.plans[]` contiene **fases**, no planes autónomos. La ausencia de API v2 bloquea la creación de entidades padre v2; no bloquea por sí sola conservar documentalmente un plan o relevo mediante campos v1 admitidos.

Para una petición explícita de guardado, identificar el resultado exigido: conservar el documento íntegro o materializar una entidad estructurada independiente. Si el esquema disponible permite conservar íntegramente lo solicitado, ejecutar el guardado autorizado y su relectura. Comunicar la representación empleada y sus límites; no pedir otra confirmación por usar v1 cuando satisface el encargo. Si se exige la entidad v2, una relación nativa o una operación que v1 no admite, señalar la incompatibilidad concreta y no sustituirla silenciosamente por texto ni afirmar que el guardado documental cumple ese requisito.

- Con un objetivo explícito, guardar un único registro `kind=goal`, nuevo o existente según el encargo. Conservar separados e íntegros el literal del objetivo, el plan y el relevo en `content` o en sus registros documentales ya existentes; mantener sus fuentes y versiones. Incorporar a `goal.plans[]` únicamente las fases y trabajos explícitos que admita v1. No convertir el plan completo en una fase ni inventar tareas, campos, `plan_id` o relaciones nativas v2.
- Si solo se pide conservar un documento y no existe objetivo definido, usar un recuerdo documental `kind=context` cuando el contrato y la autorización lo permitan. No inventar un objetivo para guardarlo. Un recuerdo documental tiene ID y revisión propios, pero no es una entidad plan v2. Si ya existe, actualizarlo con su ID y versión; no crear un registro paralelo. No fusionar varios planes ni sobrescribir literales para encajarlos en v1.
- Recuperar los registros existentes, comprobar destino, autorización, permisos y STOP; preservar IDs, contenido e historial. Aplicar el [flujo de Memoria Viva](../../bago5-memoria-viva/SKILL.md): escribir con el control de concurrencia admitido, releer la revisión devuelta y cotejar los literales y la estructura solicitados antes de entregar ID y versión. Ante respuesta incierta, reconciliar antes de reintentar; una búsqueda vacía no justifica crear otro registro.
- Si falta la fuente literal, declarar `NO_RECUPERADO`; no reconstruirla concatenando fases. Si el contrato no permite conservar un dato requerido, mantener pendiente la operación afectada e identificar ese dato y la incompatibilidad. No migrar, cambiar de almacén ni reducir requisitos sin autorización.

El preflight de este encargo cubre **guardar, releer y entregar el plan**. Las herramientas necesarias para ejecutar sus fases futuras no son un requisito para conservarlo. Guardar el plan tampoco ejecuta sus fases ni satisface su aceptación.


## Lectura y actualización en alifememories.com

Usar la app ALIFE Memoria Viva nativa, con recurso OAuth `https://alifememories.com/mcp`. Consultar `get_memory_identity` y cotejar `memory_id`, el proyecto y los permisos efectivos. Leer el objetivo y el registro literal por su ID nativo. Cuando el plan figure como contexto, conservar su ID, versión y texto, y vincularlo desde el objetivo con una referencia al registro. Mantener la procedencia histórica en sus propios campos.

## Actualizar las tarjetas de Objetivos y planes

Al pedir «actualiza el progreso», «marca una tarea» o «cierra una fase», el destino es la tarjeta estructurada que muestra la interfaz. Usa su título, `phase_order` e ID recuperados del objetivo. La numeración visible empieza en uno y puede diferir del ID. Una etapa previa descrita solo en el plan literal se informa por separado y no cuenta como cierre de una tarjeta.

1. Relee el objetivo con `get_memory` y confirma espacio, proyecto, versión y permiso de escritura. Localiza la fase en `goal.plans[]` y los trabajos en `tasks[]` por ID estable. Anota estado, dependencias, criterios y contador antes del cambio.
2. Envía un parche mínimo por ID mediante `patch_memory`, con `expected_version` igual a la revisión recién leída. Para un trabajo edita `patch.goal.plans[].tasks[].fields.status` y su `evidence`. Para cerrar la tarjeta edita `patch.goal.plans[].fields.status` a `completed` cuando se cumplan sus criterios, dependencias y trabajos obligatorios. Si corresponde cerrar el último trabajo y la fase, envía ambos en el mismo parche.
3. Conserva los literales del objetivo y del plan. Excluye `patch.content` y el `content` de la fase de las operaciones de progreso. Si solo hay evidencia parcial, adjúntala al trabajo correspondiente, conserva el estado que justifiquen las pruebas e identifica el criterio pendiente. Si el campo está lleno, conserva la evidencia previa por referencia verificable al historial antes de resumirla.
4. Relee la revisión guardada. Verifica los IDs y campos modificados, el estado de la tarjeta y los trabajos completados sobre el total activo. Informa el antes y el después. Si solo cambió evidencia, di expresamente que el contador sigue igual. Una nota en el objetivo o un hito documental por sí solos no completan una fase visible. Ante conflicto de versión, relee y reconcilia. Con permisos de solo lectura, informa el bloqueo y el parche pendiente.

Forma del parche para una tarea completada (sustituir los marcadores por valores leídos y evidencia comprobada):

```json
{"id":"<objetivo>","expected_version":1,"patch":{"goal":{"plans":[{"id":"<fase>","tasks":[{"id":"<trabajo>","fields":{"status":"completed","evidence":"<prueba y recibo de esta tarea>"}}]}]}}}
```

## Estructura que deben compartir los agentes

- El **objetivo** es un único registro `kind: goal`. `title` y `content` describen el resultado buscado y conservan su formulación literal. `goal` contiene `origin`, `state`, `domain`, `criteria`, `evidence`, `occurred_at` y `plans`.
- En el backend **legado v1**, cada entrada de `goal.plans` es una **fase histórica**, no un plan independiente. No se crea un registro por fase ni por trabajo. `phase_order` sólo ordena las fases del legado. En el contrato **v2** cada plan es una entidad padre propia y contiene fases.
- Cada fase v1 incluye `schema_version: 1`, `phase_order`, `id`, `title`, `phase_goal`, `deliverable`, `acceptance_criteria`, `depends_on_phases`, `content`, `status`, `version` y `tasks`.
- Cada trabajo está dentro de `tasks` e incluye `id`, `title`, `description`, `status`, `acceptance_criteria`, `evidence` y `depends_on`.
- Fases: `draft`, `in_progress`, `paused`, `completed`, `cancelled`. Trabajos: `pending`, `in_progress`, `completed`, `blocked`, `cancelled`. `completed` es un estado declarado; no equivale a verificación.

## Cuándo llega antes el plan que el objetivo

Si todavía no se ha descrito el objetivo, no lo inventes ni guardes el plan como fase suelta. Aplica la [compatibilidad de guardado](#compatibilidad-de-guardado) para conservar el documento cuando eso sea lo solicitado; si se exige un objetivo estructurado, pide solo el dato esencial que falte y mantén ese efecto pendiente. Cuando el objetivo ya esté definido y su guardado autorizado, vincula las fases explícitas a ese resultado y guarda el objetivo con sus fases en una sola operación. No inventes entregables, criterios, tareas, dependencias ni evidencias.

## Envío a Memoria Viva

1. Inspecciona el esquema de `save_memory` disponible en la sesión. Si acepta directamente los campos v1 anteriores, envíalos así.
2. Si el conector expone el esquema anterior de `goal.plans` y solo admite `id`, `title`, `status`, `version` y `content`, usa su sobre de compatibilidad. Conserva esos cinco campos en el nivel exterior. En `content` coloca exactamente `PLAN_FASE_V1`, seguido por un salto de línea y un objeto JSON completo de fase v1. El `content` interior del objeto JSON contiene el texto literal íntegro del plan.
3. Los valores exteriores de `id`, `title`, `status` y `version` deben coincidir exactamente con los mismos campos del JSON interior. El servidor comprueba esa coincidencia, valida el objeto v1 y almacena la fase normalizada; nunca almacenes el sobre como texto del plan.
4. La prohibición de prosa libre en el `content` exterior afecta al **sobre de una fase**, no al `content` documental del recuerdo. No uses otro envoltorio, nombres de campos o estados. Si la herramienta rechaza el sobre o no permite conservar todos los campos, deja pendiente esa escritura estructurada e informa del rechazo; aplica la [compatibilidad de guardado](#compatibilidad-de-guardado) sin reducir el resultado solicitado.

Ejemplo de sobre (el bloque `<FASE_V1_JSON>` debe sustituirse por JSON real, no conservarse como marcador):

```json
{
  "id": "fase-1",
  "title": "Preparación",
  "status": "draft",
  "version": 1,
  "content": "PLAN_FASE_V1\n<FASE_V1_JSON>"
}
```

## Reglas de consistencia

- IDs de fase únicos y estables; `phase_order` único y ordenado. Una fase solo puede depender de fases anteriores.
- IDs de trabajo únicos dentro de su fase; dependencias solo a trabajos de esa misma fase y sin ciclos.
- Conserva íntegro el plan literal en cada `content` interior. Los campos estructurados lo describen, no lo sustituyen.
- No deduzcas trabajos desde prosa general. Registra solo trabajos expresamente definidos o aceptados por el usuario.
- Los porcentajes se calculan a partir de trabajos activos registrados. Los estados `cancelled` quedan fuera del denominador; sin trabajos activos, no afirmes porcentaje.
- No presentes un porcentaje, un estado `completed` o una evidencia aportada como prueba de verificación. Usa solo el estado que la evidencia permita sostener.

## Trazabilidad y aceptación por alcance

No dar `PASS/VERIFIED/GO` por una casilla `completed`: obtener casos versionados, ejecución real, recibos completos, verificador y aceptación autorizada. Exigir IDs reversibles y procedencia `objetivo@revisión → plan@versión → fase → trabajo → caso → ejecución → evidencia → verificación → aceptación`. Conservar las revisiones recuperadas, los IDs de fase y trabajo y el alcance documental de los cierres históricos. Sin API v2, los identificadores de prueba/recibo no se inventan ni se escriben en campos incompatibles.

Antes de actualizar el servicio nativo, contrastar **fuente de la interfaz realmente desplegada**, **DDL y migraciones aplicadas**, firma MCP real, ACL, semántica de estados y recorrido UI real. Un prototipo y una skill no acreditan esa funcionalidad. Si falla acceso, fuente o prueba, `NO_RECUPERADO/NOT_RUN/NO_GO`; conservar la aplicación vigente.
