# Guía de adopción y ejemplos

[README en español](../../README.es.md) · [Especificación en español](especificacion.md)

Crea un mapa cuando las fuentes del repositorio ya existen y cuesta saber cuál consultar según la tarea. La [plantilla original](../../templates/REPO_CONTEXT.md) proporciona el archivo que se puede copiar. Las explicaciones siguientes ayudan a completarlo sin imponer un ciclo de trabajo nuevo.

## Adapta la plantilla

1. Copia la plantilla a la raíz como `REPO_CONTEXT.md` y enlázala desde el README.
2. Indica el nombre del proyecto, la versión **0.1**, su unidad de trabajo y la fuente que documenta sus reglas.
3. Identifica la fuente de publicación o entrega. Explica qué puede verificar un lector local y qué puede afirmar un lector remoto.
4. Completa las cuatro columnas de la tabla con las fuentes que realmente existen. Una misma fuente puede responder varias preguntas si explicas qué sección usar y cuál es su autoridad.
5. Añade rutas breves de lectura. Explica de dónde sale la unidad seleccionada y cuándo dejar de abrir archivos.

Registra **None** si hay constancia de que un elemento no existe, **Not documented** si falta una fuente mantenida y **Unknown** si la información disponible no permite responder. Conserva estas distinciones al adaptar los ejemplos.

## Mapa para un proyecto pequeño

Si un único registro documenta el trabajo activo, los cierres y los planes con la misma autoridad, puedes sustituir tres filas por una. Si tampoco mantienes documentos de arquitectura o decisiones, agrupa esas dos ausencias. Conserva las demás filas y las cuatro secciones de la plantilla.

| Topic / purpose | Source | Authority | Read when |
| --- | --- | --- | --- |
| Current Work / Last Completed Work / Planned Work | `README.md#trabajo` · usa las entradas activas, el último cierre o la cola según la pregunta | Registro de trabajo | Estado, cierre o planificación |
| Architecture / Decisions | Not documented | Sin fuente mantenida | Diseño o motivos |

Si una fuente cambia de autoridad o requiere una selección distinta, separa las filas. En el mapa real, convierte la ruta en un enlace relativo a la sección.

## Ejemplo por fases

En **Workshop Planner**, un proyecto ficticio para organizar talleres, el estado en `CURRENT_STATE.md` selecciona la fase activa y el último cierre. `ROADMAP.md` conserva las reglas y la secuencia de fases. `NOTES.md` reúne los extractos de estructura, decisiones y evidencia.

| Tarea | Ruta de lectura |
| --- | --- |
| Determinar qué se está haciendo | Abre `CURRENT_STATE.md` y selecciona la fase marcada como activa. Consulta el último cierre solo si ayuda a entenderla. |
| Planificar la fase siguiente | Comprueba el estado, consulta la secuencia y verifica el cierre previo si resulta necesario. Una fase en el plan todavía puede requerir aprobación. |
| Revisar la evidencia | Usa el estado para identificar la fase y selecciona en `NOTES.md` el cierre o las comprobaciones de la versión correspondiente. |

El [ejemplo por fases en inglés](../../examples/phase-based.md) incluye el mapa y los extractos de las fuentes ficticias.

## Ejemplo por funcionalidades

En **Pocket Notes**, una aplicación ficticia de notas personales, `FEATURES.md` conserva los estados, los criterios y las finalizaciones. `docs/DESIGN.md` contiene la estructura y las decisiones. `docs/EVIDENCE.md` registra comprobaciones y revisiones para una funcionalidad y una referencia concretas.

Si solo te preguntan por las pruebas de **F2 en N2**, puedes ir directamente al registro de evidencia. Para revisar el contrato de **F2**, selecciona la funcionalidad y sus condiciones en `FEATURES.md`. Busca luego en `docs/EVIDENCE.md` la evidencia de F2 para su referencia **N2**. La comprobación aprobada para **F1** en **N1** solo cubre ese trabajo. Para F2 en N2 siguen sin ejecutarse las comprobaciones y no hay una revisión registrada. Detén la lectura en ese punto si la tarea consiste en confirmar su evidencia.

El [ejemplo por funcionalidades en inglés](../../examples/feature-based.md) muestra el mapa y los extractos. Los [casos adicionales](../../examples/generalization-validation.md) ejercitan la misma convención con sprints, releases, investigación y operaciones.

## Comprueba el mapa antes de entregar

- Abre el enlace del README y comprueba que las referencias reales se resuelvan desde la ubicación del mapa.
- Formula una pregunta de estado, otra de planificación y otra de evidencia. Para cada una, verifica que puedas seleccionar la fuente y reconocer cuándo has leído lo suficiente.
- Comprueba que el texto permita distinguir trabajo local, commits, publicación y despliegue, y que limite las afirmaciones sobre evidencia a la referencia observada.
- Si una fuente falta o no es accesible, deja claro qué información falta. Si dos fuentes discrepan, aplica la autoridad declarada y conserva cualquier incertidumbre pendiente.

La [lista de aceptación original](../../docs/research.md#manual-acceptance-checklist) contiene los escenarios y la evidencia histórica. Los ejemplos inventados sirven para practicar la lectura y no acreditan una publicación ni una implementación real.
