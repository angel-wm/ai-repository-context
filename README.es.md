# AI Repository Context

[English](README.md) · **Español**

[![Última versión publicada](https://img.shields.io/github/v/release/angel-wm/ai-repository-context?logo=github)](https://github.com/angel-wm/ai-repository-context/releases/latest) [![Licencia CC0-1.0](https://img.shields.io/badge/Licencia-CC0--1.0-blue)](LICENSE) [![Convención 0.1](https://img.shields.io/badge/Convenci%C3%B3n-0.1-374151)](docs/es/especificacion.md)

AI Repository Context es una convención abierta y ligera de Markdown para personas, asistentes de IA y otras herramientas. Un archivo `REPO_CONTEXT.md` en la raíz indica qué fuentes existentes consultar, qué autoridad tiene cada una y cuándo leerla.

El estado, los planes, la arquitectura, las decisiones y la evidencia suelen estar repartidos entre varios documentos. El mapa permite encontrar la fuente pertinente sin tener que reconstruir la estructura del repositorio ni leer todos sus archivos.

Consulta el [mapa de este repositorio](REPO_CONTEXT.md) para ver su contexto y sus reglas de lectura. Está en inglés.

```mermaid
flowchart TD
    A["README.md"] --> B["REPO_CONTEXT.md"]
    B --> C["Fuentes del proyecto"]
```

## Pregunta en lenguaje natural

Pregunta como lo harías normalmente. No necesitas conocer rutas de archivos, números de tickets ni términos propios del proyecto. Cuando el asistente tenga el mapa, podrá usar tu pregunta para localizar las fuentes pertinentes.

| Tú preguntas | Qué conviene consultar |
| --- | --- |
| ¿En qué quedamos? | El trabajo en curso y los últimos avances registrados |
| ¿Qué sigue? | Los planes, las dependencias y las aprobaciones necesarias |
| ¿Por qué lo hicimos así? | La decisión original, sus motivos y los cambios posteriores |
| ¿Ya se puede publicar? | Los criterios de publicación y los resultados de las pruebas de esa versión |

Si hay varias tareas que podrían responder a «¿En qué quedamos?», el asistente puede enumerarlas y preguntarte a cuál te refieres.

## Cómo adoptar la convención

1. Copia la [plantilla reutilizable](templates/REPO_CONTEXT.md) a la raíz del repositorio que va a adoptarla y guárdala como `REPO_CONTEXT.md`.
2. Adapta la plantilla a las fuentes que ya utiliza el proyecto. Sustituye los marcadores por enlaces, explica qué fuente tiene autoridad para cada tema e indica cuándo consultarla. Señala de forma explícita la información que falta.
3. Añade al README principal una frase como esta:

   ```markdown
   Para ver el contexto del proyecto y saber qué fuentes consultar según la tarea, lee [REPO_CONTEXT.md](REPO_CONTEXT.md).
   ```

Los archivos de instrucciones existentes también pueden enlazar el mapa. Cada lector debe encontrar un enlace o recibir una indicación directa para consultarlo. Mantén el mapa en `REPO_CONTEXT.md` y evita duplicarlo en el README.

Registra los avances rutinarios en las fuentes que ya mantienen el estado del proyecto. Actualiza el mapa cuando cambie la ubicación de una fuente, su autoridad o las reglas de lectura.

## Cómo cargar el contexto de forma progresiva

1. Empieza por el mapa y las instrucciones aplicables del repositorio.
2. Identifica qué fuentes requiere la tarea.
3. Lee esas fuentes y amplía la consulta solo cuando haga falta.
4. Detente cuando las fuentes sustenten la respuesta o permitan identificar una carencia concreta.

Respeta las lecturas obligatorias y las reglas de aprobación del proyecto.

## Documentación en español

| Qué quieres hacer | Documento |
| --- | --- |
| Consultar los requisitos, el significado de los campos y las reglas de lectura | [Especificación v0.1 en español](docs/es/especificacion.md) |
| Adaptar la plantilla y entender cómo se usa en proyectos por fases o por funcionalidades | [Guía de adopción y ejemplos](docs/es/guia-adopcion.md) |

La [especificación original en inglés](SPEC.md) es la única definición normativa. Los casos ficticios incluyen extractos de todas las fuentes a las que remiten. Los [casos adicionales de validación](examples/generalization-validation.md) y la [investigación con la lista de comprobación manual](docs/research.md) están disponibles en inglés.

Puedes consultar los ejemplos originales en inglés de una [aplicación de notas por funcionalidades](examples/feature-based.md) y un [proyecto de talleres por fases](examples/phase-based.md).

## ¿Cuándo resulta útil un mapa?

Usa un mapa cuando cueste encontrar la fuente adecuada o determinar cuál tiene autoridad. En un proyecto pequeño, una sola fila puede enlazar al registro que reúne el trabajo activo, el último cierre y los planes. Agrupa los temas sin documentación solo si se consultan en las mismas circunstancias. La [comparación de seis consultas](docs/reading-cost.md) muestra cuánto texto añade el mapa en un proyecto pequeño.

## Estado

El repositorio es público.

La [especificación](SPEC.md) define la propuesta abierta **0.1**. Las [etiquetas Git](https://github.com/angel-wm/ai-repository-context/tags) y las [releases de GitHub](https://github.com/angel-wm/ai-repository-context/releases), cuando existen, identifican versiones fijas. Consulta una de ellas si necesitas reproducir una versión concreta, porque `main` puede seguir cambiando.

## Mantenimiento del paquete

Cada cambio documental constituye una unidad de trabajo. El repositorio carece de un gestor de tareas, un ciclo de entrega formal y una cola mantenida. Al realizar un cambio, comprueba que la especificación, la plantilla y los ejemplos sigan siendo coherentes y aplica la [lista de comprobación manual](docs/research.md#manual-acceptance-checklist) antes de la entrega.

## Licencia

El texto original de la convención, la plantilla y los ejemplos ficticios se dedican al dominio público mediante [CC0-1.0](LICENSE). Las referencias externas conservan sus propios términos.
