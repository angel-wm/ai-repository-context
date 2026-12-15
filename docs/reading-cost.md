# Reading cost on a small project

The [Iteration Board fixture](../examples/generalization-validation.md#sprint-map) is small enough that the entire map (288 words) exceeds its three sources combined (278). If a README already makes the right records easy to find, try direct links there before adding a map.

## Six questions at SB8

These are manual answers checked against the supplied records. Each row counts only the selected sections, including headings. The first three use ITERATIONS.md and the others use NOTES.md.

| Question | Sections | Words | Answer supported by the records |
| --- | --- | ---: | --- |
| Which items are active? | Rules, State | 112 | Both I4 and I5 are doing. The open sprint is S8. |
| Which item finished last? | Rules, Completions, Evidence | 129 | I3 at SB7 has a completion entry and a passing check. |
| May S9 start? | Rules, State, Completions | 147 | No. S8 lacks closeout and S9 lacks a start decision. |
| Does D1 still govern sorting? | Decisions | 31 | D2 superseded D1 to retain each user's choice. |
| Did I4 pass at SB8? | Evidence | 34 | Checks were not run. I3's pass belongs to SB7. |
| What supplies the filter? | Structure | 20 | The intended design uses a board store. Runtime behavior is unknown. |

As a separate conflict check, [E07](../examples/generalization-validation.md#e07-conflicting-sources) supplies equally authoritative running and closed records for X5. Its state remains **Unknown**. This variant belongs to a different fixture and is excluded from the counts.

## Comparing reading strategies

| Strategy | Six separate tasks, fresh reads | One task with reuse |
| --- | ---: | ---: |
| All three sources without a map | 1,668 | 278 |
| Map plus selected sections | 2,201 | 520 |
| Known sections without a map | 473 | 232 |

In one task, reuse counts each section and the map at most once. Direct access assumes perfect knowledge of the relevant sections. Reading everything is a comparison point, not a prediction of how an assistant searches. Neither comparison measures discovery effort.

The explicit I4/SB8 question illustrates a smaller saving within the mapped route. Once the map is available, Evidence alone takes 34 words. Adding State would take the total to 86 without changing the answer. A question about the **current** item would still need state selection.

## Reproduce the counts

Use the first four fenced Markdown blocks of the [sprint example](../examples/generalization-validation.md#sprint-map) in this release. Exclude fences, walkthroughs and surrounding prose. Count whitespace-separated strings, including Markdown syntax. The blocks contain 288, 42, 149 and 87 words respectively. Split the last two blocks at level-two headings, keeping each heading with its section. Rules, State, Completions, Structure, Decisions and Evidence contain 60, 52, 35, 20, 31 and 34 words respectively.

These are document measurements and a manual evidence check. They do not measure tokens, latency, model accuracy or the behavior of independent assistants. For a model comparison, use fresh sessions per question with the same model, tools and source files, varying only map availability. Keep this answer key and the fixture walkthroughs out of both inputs. Record the answer, unsupported claims, files and text read, and elapsed time before scoring against the table.
