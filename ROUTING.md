# Which tables needed a model?

**CompleteTech LLC** · [Overview](README.md) · [Methods](METHODS.md) · [Live and replayed results](data/routing.csv)

A literal column matcher read 22 of 40 observations correctly on the eight primary papers. Adding whole-word matching and a frozen vocabulary raised this to **27 of 40** without any model calls. Two tables remained unresolved. We used those as a test of selective fallback.

## The measured workflow

```mermaid
flowchart TD
    input["Prepared table and requested metric"] --> match{"One matching header?"}
    match -->|Yes| direct["Read the source column in code"]
    direct --> ready{"Any readable values?"}
    ready -->|Yes| evaluate["Grade method, value and direction"]
    match -->|No| model["Ask Qwen3 to select a header"]
    ready -->|No| model
    model --> valid{"One exact source label with an arrow?"}
    valid -->|Yes| read["Read values and direction in code"]
    read --> evaluate
    valid -->|No| miss["Abstain and count missing observations as misses"]
    classDef process fill:#001F3F,stroke:#00A7FD,color:#F8FAFC
    classDef decision fill:#005ADD,stroke:#00A7FD,color:#FFFFFF
    classDef result fill:#FFC300,stroke:#001F3F,color:#001F3F
    class input,direct,model,read process
    class match,ready,valid decision
    class evaluate,miss result
```

The matcher uses column labels. The model sees the dataset, requested metric and labels. Code reads the numbers from the source, and the grader checks the result afterward. The route never consults the expected answers. A valid-looking choice can still select the wrong column.

## Live execution

| Evaluation set | Fallback model | Correct | Tables read directly | Model calls | Tokens |
| --- | --- | ---: | ---: | ---: | ---: |
| Primary | Qwen3 0.6B | 40/40 | 6/8 | 2 | 257 |
| Primary | Qwen3 1.7B | 32/40 | 6/8 | 2 | 242 |
| Additional | Qwen3 0.6B | 9/13 | 2/3 | 1 | 127 |
| Additional | Qwen3 1.7B | 13/13 | 2/3 | 1 | 124 |

The team chose this rule after seeing ambiguity in the primary inputs. Those results are exploratory. The implementation was fixed before testing the three additional papers. All live calls used the original header question.

- **LIR** had two plausible matches. Qwen3 0.6B recovered all eight observations. Qwen3 1.7B missed all eight.
- **CB-GVAE** used an abbreviation outside the frozen vocabulary. Both models recovered all five observations.
- **G2PT** was the only additional paper that required a call. The smaller model omitted the direction arrow, so the reader rejected the label and all four observations were misses. The larger model returned a usable label.

[Results by paper](data/checks-by-paper.csv) identify which branch ran. The deterministic controls in [controls.csv](data/controls.csv) are repeated for each model for comparison. They use zero model tokens.

## What a replay suggests

Replacing the fallback question with the experimental preference would have yielded 40/40 in two calls for each model, using 302 tokens on 0.6B and 291 on 1.7B. This calculation combines the stored predictions from the same eight papers. It has no new elapsed time and provides no independent validation.

## How to test a learned router

The current policy uses fixed rules. A future experiment could choose between deterministic extraction, a small model, a larger reasoning model and abstention. Train on separate papers using features available before grading, such as the number of label matches, missing units and header depth. Include missing metrics, conflicting directions and multi-level tables.

Freeze the routing policy before testing on new paper families. Compare it with the fixed rule and always calling each model at the same token budget. Measure exact observation accuracy first, then wrong accepted values, abstentions, whole-table success, calls and token use. Report uncertainty by paper so a single header decision cannot masquerade as many independent wins.

[CompleteTech LLC](https://www.complete.tech) · *Innovation at Every Integration*
