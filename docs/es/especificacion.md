# Especificación de AI Repository Context

[README en español](../../README.es.md) · [Original en inglés](../../SPEC.md)

**Versión de la convención: 0.1.** Esta traducción facilita la consulta. La definición normativa es el [original en inglés](../../SPEC.md).

## Propósito

La convención ofrece una interfaz pequeña para descubrir el contexto de un repositorio. Define significados compartidos, referencias a fuentes existentes y reglas para leer solo lo que exige una tarea. Conserva los nombres de archivo, el modelo de trabajo, el ciclo de vida y los criterios de finalización del proyecto. La documentación, la gestión del trabajo, las aprobaciones, los registros de decisiones, la verificación del comportamiento y la publicación siguen a cargo de los procesos del proyecto.

En el original, **MUST** indica un requisito, **SHOULD** una recomendación y **MAY** una opción. Las plantillas y los ejemplos ilustran la especificación.

## Descubrimiento

Se recomienda enlazar el archivo `REPO_CONTEXT.md` desde una entrada habitual del repositorio, preferiblemente su `README.md` raíz. Basta una frase breve o un enlace. Archivos de instrucciones como `AGENTS.md` o `CLAUDE.md` también pueden enlazarlo. El README debe evitar duplicar el mapa.

```text
README.md          → entrada al mapa
REPO_CONTEXT.md    → mapa del contexto
documentos vigentes → fuentes autorizadas por tema
```

Los lectores llegan al mapa mediante un enlace o una indicación explícita. La convención funciona sin depender de la detección automática ni de un asistente, una plataforma o una integración específica.

## Contenido básico

Una **unidad de trabajo** es el término que el proyecto usa para una porción de trabajo con sentido propio. Puede ser una funcionalidad, una fase, un sprint, una release, un experimento, un cambio de mantenimiento u otro concepto propio del proyecto. Es vocabulario compartido. El proyecto conserva sus objetos, identificadores, ciclos y perfiles.

Todo mapa debe dar cuenta de los siguientes temas. Se pueden agrupar varios temas en una fila o remitirlos a una misma fuente.

| Tema | Qué identifica |
| --- | --- |
| Proyecto | Propósito del repositorio y fuente que lo describe. |
| Estado publicado | Fuente de publicación o entrega, interpretada según la versión visible. El estado local y el despliegue se evalúan por separado. |
| Modelo de trabajo | Nombre de la unidad de trabajo y reglas propias del proyecto o su ciclo de vida. |
| Trabajo actual | Las unidades declaradas activas por esas reglas, que pueden ser cero, una o varias. Una unidad terminada deja de estar activa aunque conserve una etiqueta de actualidad. |
| Último trabajo completado | La finalización más reciente según los registros y criterios del proyecto. |
| Trabajo planificado | Trabajo futuro registrado. Su presencia en una lista no concede autorización para ejecutarlo. |
| Arquitectura | Fuentes que describen la estructura o la arquitectura prevista. Distingue entre diseño e implementación cuando corresponda. |
| Decisiones | Decisiones registradas, razones y, si se conoce, estado o decisión que las sustituyó. |
| Validación y evidencia | Comprobaciones, revisiones, observaciones y limitaciones vinculadas a un trabajo o referencia verificable. |
| Reglas de lectura | Cómo seleccionar las fuentes para cada tarea y cuándo detenerse. |

Usa **None** cuando el proyecto registre que el elemento no existe, **Not documented** cuando falte una fuente mantenida y **Unknown** cuando la información disponible no permita establecer la respuesta. La ausencia de documentación por sí sola no permite concluir que no hubo trabajo o decisiones.

## Estructura del mapa

El archivo Markdown en la raíz debe tener cuatro secciones.

1. **Proyecto.** Identidad, versión de la convención, referencia descriptiva, término local para la unidad de trabajo y referencia al modelo de trabajo o indicación explícita de su ausencia.
2. **Estado publicado.** Fuente de publicación o entrega, o indicación explícita de su ausencia. Incluye el repositorio o la referencia que declare el proyecto, si los hay, y una regla de visibilidad.
3. **Mapa de fuentes.** Referencias para los demás temas del contenido básico.
4. **Reglas de lectura.** Rutas según la tarea, selección de referencias y manejo de incertidumbre.

La tabla del mapa debe conservar cuatro columnas. Estos son los encabezados y significados del original.

| Columna | Qué debe expresar |
| --- | --- |
| `Topic / purpose` | La pregunta que resuelve la fuente. Añade un calificativo solo si el tema por sí solo resulta insuficiente. |
| `Source` | Enlace Markdown relativo, referencia a una sección o regla que explique cómo elegir la fuente. |
| `Authority` | Si la fuente es autorizada para el tema, constituye un resumen o aporta material de apoyo. |
| `Read when` | La tarea o condición que hace necesario leerla. |

La autoridad se limita al tema y a la versión observada. Una decisión establece lo que se registró. Un informe registra resultados para su referencia indicada. Un resumen conserva su papel de apoyo frente a la fuente autorizada.

Resuelve los enlaces desde el mapa. Explica cómo se selecciona cada registro. En documentos extensos, prefiere enlaces directos a las secciones. Un directorio o patrón solo indica una ubicación.

Si dos fuentes discrepan, aplica la autoridad declarada para ese tema e indica cualquier desacuerdo que siga abierto. Si una referencia falta o resulta inaccesible, identifica qué contexto se pierde y avanza hasta donde permitan las fuentes disponibles. Si usas un resumen como apoyo, indica que la fuente autorizada sigue sin consultarse.

Actualiza el mapa cuando cambien las ubicaciones, la autoridad o las reglas de lectura. Mantén las novedades rutinarias en sus fuentes vigentes. La convención no requiere metadatos iniciales, un esquema rígido, versiones por fuente, fechas ni puntuaciones de autoridad.

## Lectura progresiva

Empieza por las instrucciones aplicables, el mapa y las fuentes necesarias para la tarea. Respeta las lecturas obligatorias y las reglas de aprobación propias del proyecto. Interpreta cada referencia dentro de su alcance. Un enlace a una incidencia, ejemplo o plan por sí solo no autoriza acciones.

Usa directamente la unidad o versión solicitada cuando las reglas lo permitan. Consulta el estado del proyecto para completar la selección o verificar el estado, las dependencias o la autoridad cuando corresponda. Si varias unidades encajan, indica cuáles y limita la revisión al alcance solicitado.

Reutiliza la información durante la tarea mientras sigan siendo aplicables la fuente y la versión consultadas. Vuelve a comprobar los datos cambiantes cuando su vigencia afecte la respuesta o la acción.

| Tarea | Lectura inicial | Amplía si hace falta |
| --- | --- | --- |
| Entender el estado | Fuente de estado y registros de trabajo pertinentes | Último resumen de finalización |
| Revisar un trabajo | Contrato, alcance de implementación y evidencia de la unidad seleccionada | Arquitectura, decisiones y código afectados |
| Planificar | Estado, planes y reglas del modelo de trabajo | Cierre del trabajo previo y dependencias necesarias |
| Resolver una duda de arquitectura | Núcleo o sección de arquitectura pertinente | Código, especificaciones o decisiones que la sustentan |
| Investigar una decisión | Índice o búsqueda dirigida | Decisión, motivos y cadena de sustituciones |
| Auditar evidencia | Registro de la unidad y versión examinadas | Informes, revisiones y observaciones que ese registro cite |

Detente cuando las fuentes respalden la respuesta o dejen establecer un vacío concreto. Sigue cadenas de enlaces y consulta historiales completos solo cuando la tarea o el proyecto lo requieran.

## Visibilidad de la publicación

Un lector remoto debe describir únicamente la versión publicada que obtuvo y tratar el trabajo local que no puede ver como **Unknown**. Un archivo comprimido o un texto pegado de procedencia incierta no confirma publicación. La versión que se consulta puede diferir de la rama predeterminada, el estado remoto más reciente, una release o un despliegue.

Un lector local debe distinguir entre cambios en el árbol de trabajo, commits y evidencia de publicación. Un árbol limpio o un commit local no bastan para probar publicación. Indica si la comparación remota se basa en referencias almacenadas y señala la versión o referencia que pudiste establecer. El mapa debe evitar mantener una copia del último commit o la última release publicada. La fuente de entrega indica dónde buscar y por sí sola no demuestra que coincida con la copia examinada.

## Versionado y alcance

Declara **0.1** en los mapas y en la especificación. Las correcciones editoriales pueden usar `0.1.x`. Los cambios de significado o estructura incompatibles requieren `0.2` y una breve explicación en la especificación. Actualizar las referencias de un proyecto conserva la versión de la convención.

La versión 0.1 requiere Markdown y un sistema de archivos. Perfiles formales, scripts, esquemas, agentes, RAG, CI, generadores, validadores, servicios, decisiones automáticas y publicación automática quedan fuera de su alcance.
