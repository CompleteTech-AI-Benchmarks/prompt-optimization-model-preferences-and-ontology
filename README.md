# Prompt optimization with model preferences and ontology

**CompleteTech LLC** · Research tables, study 02 · December 27, 2026

[Download the interactive report](https://github.com/CompleteTech-AI-Benchmarks/prompt-optimization-model-preferences-and-ontology/raw/refs/heads/main/report.html) · [Results by paper](PAPERS.md) · [Methods](METHODS.md) · [CSV files](data/) · [Routing experiment](ROUTING.md)

**No prompt order won across tasks.** On Qwen3 1.7B, putting the ontology first improved full-table extraction from 22 to 26 correct observations out of 40. All four gains came from one paper. On 0.6B, putting the preference first helped header selection. The two orders tied in the other two comparisons.

![Accuracy of five prompt conditions on full-table extraction and header selection for both Qwen3 sizes. Exact counts follow.](assets/accuracy.png)

## What did each addition change?

A **preference** is a short experimental reminder chosen on development data. An **ontology** is a glossary built from the requested metric, domain aliases and the source headers. The arrow shows the order in which the two additions appear in a single prompt.

Each score counts correct observations out of 40 on the same eight held-out papers. The model either returns all the values or selects a header so that code can read the values.

| Prompt | 0.6B · all values | 1.7B · all values | 0.6B · header | 1.7B · header |
| --- | ---: | ---: | ---: | ---: |
| Baseline | 7 | 5 | 31 | 32 |
| Preference | **14** | 13 | **36** | **40** |
| Ontology | 0 | 23 | 17 | 27 |
| Preference → ontology | **14** | 22 | 26 | **40** |
| Ontology → preference | **14** | **26** | 18 | **40** |

- **Full-table extraction.** The 1.7B gain from putting ontology first came entirely from S++. The two orders each used 3,764 tokens. Only six of eight papers triggered a glossary, so the order actually changed the prompt on 27 observations.
- **Header selection.** For 1.7B, the preference alone got all 40 correct in 1,123 tokens. Either combined prompt used 1,403 tokens for the same score. For 0.6B, adding either glossary order lowered accuracy relative to the reminder alone.
- **Additional papers.** Both sizes scored 13/13 with the header reminder alone. Both orders scored 8/13 on 0.6B and 13/13 on 1.7B. This was a later check on three papers, reported separately.

![Input and output tokens by model, extraction task and prompt order.](assets/tokens.png)

## When can code do the work?

A unique metric match let code read six of eight tables without inference. On the other two, a local model chose the column. The 0.6B version got **40/40 with 257 tokens** in this exploratory run, then **9/13** on three new papers. The 1.7B version scored **32/40**, then **13/13**.

[See the routing workflow, failures and proposed next test](ROUTING.md). The policy was a fixed rule. Learning how to allocate work remains an open research question.

## Explore the evidence

Save [report.html](report.html) using GitHub’s **Download raw file** button and open it locally. It works offline. Filter by task, paper or evaluation set and switch between accuracy and tokens.

| Question | Evidence |
| --- | --- |
| How did each paper score? | [Paper versions and scores](PAPERS.md) · [Per-paper CSV](data/per-paper.csv) |
| How often did each strategy work? | [Summary and timing](data/summary.csv) · [Scoring diagnostics](data/diagnostics.csv) |
| How were the options selected? | [Development scores](data/development.csv) · [Protocol and limits](METHODS.md) |
| Where did the order or glossary format matter? | [Different prompts only](data/order.csv) · [Format comparison](data/formats.csv) |
| How did controls and routing perform? | [Controls](data/controls.csv) · [Routing](data/routing.csv) · [Checks by paper](data/checks-by-paper.csv) |

The [model preferences study](https://github.com/CompleteTech-AI-Benchmarks/prompt-optimization-model-preferences) uses the same baseline and preference runs. The released optimizer left both local model identifiers unchanged. The measured reminder effects come from experimental profiles.

---

[CompleteTech LLC](https://www.complete.tech) · *Innovation at Every Integration* · @CompleteTechLLC · 1-844-TECH-WIN

CompleteTech LLC reserves all rights in its names, marks, tagline and brand artwork.
