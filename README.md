<!-- showcase:banner:start -->
<p align="center">
  <img src="docs/images/banner.png" alt="prompt-optimization-model-preferences-and-ontology by CompleteTech LLC" width="100%">
</p>
<!-- showcase:banner:end -->

<!-- showcase:nav:start -->
**CompleteTech AI Benchmarks** · [All repositories](https://github.com/CompleteTech-AI-Benchmarks) · [Contributing](https://github.com/CompleteTech-LLC/.github/blob/main/CONTRIBUTING.md) · [Security](https://github.com/CompleteTech-LLC/.github/blob/main/SECURITY.md)
<!-- showcase:nav:end -->

<div align="center">

# Model Preferences and Ontology

<!-- showcase:badges:start -->
![Language HTML](https://img.shields.io/badge/language-HTML-1E3A8A)
![Type Workspace](https://img.shields.io/badge/type-Workspace-005ADD)
![License CC-BY-4.0](https://img.shields.io/badge/license-CC--BY--4.0-64748B)
<!-- showcase:badges:end -->

<!-- showcase:tagline:start -->
<!-- showcase:tagline:generated sha256=b8240c0f259bfa5f109ff8b82aa8e17a70702a6d720ad260a604b62491f5ff6a -->
**Read benchmark results on how model preferences and ontology glossaries change Qwen3 accuracy on research tables.**
<!-- showcase:tagline:end -->

</div>

---

## About

**CompleteTech LLC** · Research tables, study 02 · December 27, 2026

[Download the report and data (ZIP)](https://github.com/CompleteTech-AI-Benchmarks/prompt-optimization-model-preferences-and-ontology/archive/refs/heads/main.zip) · [Results by paper](PAPERS.md) · [Methods](METHODS.md) · [CSV files](data/) · [Routing experiment](ROUTING.md)

**No prompt order won across tasks.** On Qwen3 1.7B, putting the ontology first improved full-table extraction from 22 to 26 correct observations out of 40. All four gains came from one paper. On 0.6B, putting the preference first helped header selection. The two orders tied in the other two comparisons.

![Accuracy of five prompt conditions on full-table extraction and header selection for both Qwen3 sizes. Exact counts follow.](assets/accuracy.png)

### What did each addition change?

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

### When can code do the work?

A unique metric match let code read six of eight tables without inference. On the other two, a local model chose the column. The 0.6B version got **40/40 with 257 tokens** in this exploratory run, then **9/13** on three new papers. The 1.7B version scored **32/40**, then **13/13**.

[See the routing workflow, failures and proposed next test](ROUTING.md). The policy was a fixed rule. Learning how to allocate work remains an open research question.

## Usage

Extract the ZIP and open [report.html](report.html) in a browser. The interactive report works offline. Filter by task, paper or evaluation set and switch between accuracy and tokens.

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

## License

Text, figures and data are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); see [`LICENSE`](LICENSE).
Copyright (c) 2026 CompleteTech LLC. CompleteTech names and logos are reserved. The papers and
models used in the study belong to their owners and are not covered.

<!-- showcase:credit:start -->
<!-- generated-by: github-showcase-skill v=1.0.0 std=ct-std-v1 -->
<p align="center"><sub>README styled with <a href="https://github.com/CompleteTech-Skills/github-showcase-skill">github-showcase-skill</a> by CompleteTech LLC · <a href="https://github.com/CompleteTech-Skills/github-showcase-skill#quick-start">Get the skill</a></sub></p>
<!-- showcase:credit:end -->

<!-- showcase:footer:start -->
<p align="center">
  <a href="https://www.complete.tech">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/CompleteTech-Skills/github-showcase-skill/main/assets/brand/logo-dark.png">
      <img src="https://raw.githubusercontent.com/CompleteTech-Skills/github-showcase-skill/main/assets/brand/logo.png" alt="CompleteTech LLC" width="200">
    </picture>
  </a>
  <br>
  Built by <a href="https://www.complete.tech">CompleteTech LLC</a> · Innovation at Every Integration
</p>
<!-- showcase:footer:end -->
