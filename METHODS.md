# How we measured extraction accuracy

**CompleteTech LLC** · [Overview](README.md) · [Results by paper](PAPERS.md) · [Routing experiment](ROUTING.md)

Given a metric and a prepared research table, can a local model associate each method with the published value and the preferred direction? We compared two ways to divide this work.

| Task | What the model sees | What the model supplies | What code does |
| --- | --- | --- | --- |
| Full-table extraction | Dataset, requested metric, column labels and rows | Method–number pairs and preferred direction | Parses the response and grades the observations |
| Header selection | Dataset, requested metric and column labels | One complete source label | Matches the label, reads the direction arrow and extracts numbers from the source column |

The second task changes both the information sent to the model and the output it must produce. A difference between tasks measures the whole workflow. Within each task the matched comparisons isolate changes to the instruction.

## Paper selection and timing

| Phase | Papers | Observations | Purpose |
| --- | ---: | ---: | --- |
| Development | 2 | 31 | Select prompt components on six prepared table regions |
| Primary test | 8 | 40 | Evaluate the frozen choices, one table per paper |
| Secondary check | 3 | 13 | Repeat header selection on additional papers |

Development used [DiGress v4](https://arxiv.org/abs/2209.14734v4) and [HOG-Diff v3](https://arxiv.org/abs/2502.04308v3). They share some baseline methods. We froze each selection before the primary test. The secondary header comparison followed an exploratory routing check on the three additional papers. We kept the original choices and report this follow-up separately. [Paper versions and scores](PAPERS.md) identify each test and follow-up manuscript.

We supplied the table region, dataset, requested metric, row boundaries and normalized method labels. Where needed, we normalized uncertainty notation and multi-row labels. Arrows in the headers remained visible. Reference answers and expected directions stayed in the grader. This setup leaves paper discovery, document parsing, OCR and scientific comparability across studies unevaluated.

## Prompt selection

The released prompt optimizer did not recognize either local model identifier. We confirmed it returned the instruction unchanged, including when paired with ontology guidance. We reused the corresponding identical-input scores. A stock pass-through has no independent performance estimate.

We then tested experimental profiles through the optimizer. For each model, we compared three short reminders for full-table extraction and two for header selection. We ranked candidates within each task by correct observations, then fewer unexpected method keys, then fewer tokens. The baseline served as a comparison and was outside the candidate pool. Both sizes chose `preference_3` for full tables and `preference_1` for headers. Candidate numbers are local to each task. [Development scores](data/development.csv) include every candidate.

We applied the optimizer to the task instruction before attaching the fixed JSON output requirements and table context. The original conversational header question did not activate the extraction rule. The main comparison therefore uses the same imperative instruction with and without additions. We measured the earlier question separately as a [wording control](data/controls.csv).

## Ontology guidance and order

We used the [whole-word matching functions](https://github.com/NVIDIA/auto-ontology/blob/70e75e5b3ea1ee206a9c6e32518574e14f301016/auto_ontology/dal/search.py#L284-L308) and [glossary renderer](https://github.com/NVIDIA/auto-ontology/blob/70e75e5b3ea1ee206a9c6e32518574e14f301016/auto_ontology/retrieval/text_to_sql/react/prompts.py#L209-L230) from NVIDIA Auto Ontology. The metric vocabulary, aliases and table-specific hints were developed for this experiment. We did not evaluate the full upstream platform.

The matcher looks for the requested metric first. If it finds no direct match, it tries frozen aliases. Exactly one matching column permits a hint. A short glossary gives the position, label and any direction visible in the header. The expanded layout adds the surrounding field order. Neither form uses row values. The matcher abstained on LIR because two columns matched and on CB-GVAE because the abbreviation was missing from the vocabulary.

We selected the glossary format independently of the reminder using the same ranking. On both tasks, 0.6B selected the expanded layout and 1.7B selected the short glossary. The two combinations reverse the order of those same components within one model request. No second model call occurs. [Order comparisons](data/order.csv) exclude tables where the two requests were identical.

| Primary test, only the six tables with different requests | Preference first | Ontology first |
| --- | ---: | ---: |
| 0.6B · all values | 14/27 | 14/27 |
| 1.7B · all values | 18/27 | 22/27 |
| 0.6B · header | 13/27 | 5/27 |
| 1.7B · header | 27/27 | 27/27 |

The later [format comparison](data/formats.csv) held the format constant across sizes and tested the previously unselected option on the same tables. The short glossary alone scored 14/40 and 23/40 on 0.6B and 1.7B, respectively. The expanded layout scored 0/40 and 9/40. One incomplete 0.6B response counted as a miss. The short format performed better here, but this post-hoc comparison cannot replace the frozen result or separate every model-size effect from prompt format.

## How to read the data

- **Correct observations.** The method key must identify the right row. Its value must be numeric and equal to the source at the printed scale, and the preferred direction must agree. Missing answers, wrong types and invalid selections count as misses. Unexpected method keys are counted separately.
- **Header selection.** The entire label must match one and only one source column, including the direction arrow. Code checks for unique method names and accepts signed decimal or integer values with an optional percent sign. It retains the printed scale.
- **[Summary](data/summary.csv).** `accuracy_pct` gives every observation equal weight. `paper_mean_pct` gives every paper equal weight. `complete_tables` counts tables with all observations correct and no extra method keys. Better, tied and worse compare each paper's count to its matched baseline. Development uses a mean across table regions.
- **[Diagnostics](data/diagnostics.csv).** Gained and lost count individual changes from the matched baseline. Value and direction checks are separate. A strict table also requires a complete raw JSON object with the expected keys, no duplicates and no repairs. `pairs_anywhere` counts correct method–number pairs at any nesting level, ignoring direction and schema. It is a formatting diagnostic for the full-table task only.
- **Uncertainty.** `sign_p_two_sided` is an exact two-sided sign test on paired paper scores, omitting ties. All ties give 1. Values are unadjusted for multiple comparisons. With eight paired papers and many ties, these tests have little power. Rows from one paper can all depend on one header decision.
- **[Per-paper scores](data/per-paper.csv).** Sum `correct`, `total` and `tokens` within a split, model, task and condition to recover the main figures. Each paper contributes one call per prompt condition. [Additional checks](data/checks-by-paper.csv) use separate rows for controls, alternative formats and live routing.

## Runtime and scope

We ran [Qwen3 0.6B](https://huggingface.co/Qwen/Qwen3-0.6B-GGUF/tree/23749fefcc72300e3a2ad315e1317431b06b590a) and [Qwen3 1.7B](https://huggingface.co/Qwen/Qwen3-1.7B-GGUF/tree/90862c4b9d2787eaed51d12237eafdfe7c5f6077) in Q8_0 format with [llama.cpp b13368](https://github.com/ggml-org/llama.cpp/releases/tag/b13368). We used four CPU threads, a 4,096-token context, a 300-token output cap, temperature zero, seed 42, thinking disabled and a JSON object grammar. Each prompt received one response.

The open-source [Unstract prompt worker](https://github.com/Zipstack/unstract/blob/7061a2d100fcffcac1622e84788918c26056cc3f/workers/executor/executors/answer_prompt.py) prepared prompts and parsed results through a local adapter. We used no premium services. The experiment did not deploy the rest of the platform. Token totals include input and generated output. Elapsed seconds exclude model startup and reflect a shared machine. They are diagnostic measurements, with no hosted price implied.

The public data support recalculating reported scores. Exact instructions, source tables, answer keys, raw completions and executable benchmark code remain private. Independent regrading and fresh inference require those inputs.

[CompleteTech LLC](https://www.complete.tech) · *Innovation at Every Integration*
