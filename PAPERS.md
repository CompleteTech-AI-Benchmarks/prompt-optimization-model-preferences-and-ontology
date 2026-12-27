# Results by paper

**CompleteTech LLC** · [Overview](README.md) · [Methodology](METHODS.md) · [Download per-paper data](data/per-paper.csv)

Each cell counts correct observations. Each paper contributes one prepared table. A method, numeric value and direction must agree with the reference. All conditions use the same rows.

## Full-table extraction

### Qwen3 0.6B

| Paper | Baseline | Preference | Ontology | Preference → ontology | Ontology → preference |
| --- | ---: | ---: | ---: | ---: | ---: |
| [S++](https://arxiv.org/abs/2604.01709v1) | 0/4 | 0/4 | 0/4 | 0/4 | 0/4 |
| [GGBall](https://arxiv.org/abs/2506.07198v2) | 3/5 | 5/5 | 0/5 | 5/5 | 5/5 |
| [LIR](https://arxiv.org/abs/2611.08788v1) | 0/8 | 0/8 | 0/8 | 0/8 | 0/8 |
| [CB-GVAE](https://arxiv.org/abs/2610.34227v1) | 0/5 | 0/5 | 0/5 | 0/5 | 0/5 |
| [Directo](https://arxiv.org/abs/2506.16404v3) | 0/5 | 0/5 | 0/5 | 0/5 | 0/5 |
| [PolyGraph Discrepancy](https://arxiv.org/abs/2510.06122v2) | 4/4 | 4/4 | 0/4 | 4/4 | 4/4 |
| [GraphRCG](https://arxiv.org/abs/2403.01071v2) | 0/4 | 0/4 | 0/4 | 0/4 | 0/4 |
| [SNACK](https://arxiv.org/abs/2610.19781v3) | 0/5 | 5/5 | 0/5 | 5/5 | 5/5 |
| **Total** | **7/40** | **14/40** | **0/40** | **14/40** | **14/40** |

### Qwen3 1.7B

| Paper | Baseline | Preference | Ontology | Preference → ontology | Ontology → preference |
| --- | ---: | ---: | ---: | ---: | ---: |
| [S++](https://arxiv.org/abs/2604.01709v1) | 0/4 | 0/4 | 0/4 | 0/4 | 4/4 |
| [GGBall](https://arxiv.org/abs/2506.07198v2) | 1/5 | 0/5 | 5/5 | 0/5 | 0/5 |
| [LIR](https://arxiv.org/abs/2611.08788v1) | 0/8 | 0/8 | 0/8 | 0/8 | 0/8 |
| [CB-GVAE](https://arxiv.org/abs/2610.34227v1) | 0/5 | 4/5 | 0/5 | 4/5 | 4/5 |
| [Directo](https://arxiv.org/abs/2506.16404v3) | 0/5 | 5/5 | 5/5 | 5/5 | 5/5 |
| [PolyGraph Discrepancy](https://arxiv.org/abs/2510.06122v2) | 4/4 | 4/4 | 4/4 | 4/4 | 4/4 |
| [GraphRCG](https://arxiv.org/abs/2403.01071v2) | 0/4 | 0/4 | 4/4 | 4/4 | 4/4 |
| [SNACK](https://arxiv.org/abs/2610.19781v3) | 0/5 | 0/5 | 5/5 | 5/5 | 5/5 |
| **Total** | **5/40** | **13/40** | **23/40** | **22/40** | **26/40** |

## Header selection with code

### Qwen3 0.6B

| Paper | Baseline | Preference | Ontology | Preference → ontology | Ontology → preference |
| --- | ---: | ---: | ---: | ---: | ---: |
| [S++](https://arxiv.org/abs/2604.01709v1) | 4/4 | 4/4 | 0/4 | 4/4 | 0/4 |
| [GGBall](https://arxiv.org/abs/2506.07198v2) | 5/5 | 5/5 | 0/5 | 0/5 | 0/5 |
| [LIR](https://arxiv.org/abs/2611.08788v1) | 8/8 | 8/8 | 8/8 | 8/8 | 8/8 |
| [CB-GVAE](https://arxiv.org/abs/2610.34227v1) | 0/5 | 5/5 | 0/5 | 5/5 | 5/5 |
| [Directo](https://arxiv.org/abs/2506.16404v3) | 5/5 | 5/5 | 5/5 | 5/5 | 5/5 |
| [PolyGraph Discrepancy](https://arxiv.org/abs/2510.06122v2) | 4/4 | 4/4 | 4/4 | 4/4 | 0/4 |
| [GraphRCG](https://arxiv.org/abs/2403.01071v2) | 0/4 | 0/4 | 0/4 | 0/4 | 0/4 |
| [SNACK](https://arxiv.org/abs/2610.19781v3) | 5/5 | 5/5 | 0/5 | 0/5 | 0/5 |
| **Total** | **31/40** | **36/40** | **17/40** | **26/40** | **18/40** |

### Qwen3 1.7B

| Paper | Baseline | Preference | Ontology | Preference → ontology | Ontology → preference |
| --- | ---: | ---: | ---: | ---: | ---: |
| [S++](https://arxiv.org/abs/2604.01709v1) | 4/4 | 4/4 | 4/4 | 4/4 | 4/4 |
| [GGBall](https://arxiv.org/abs/2506.07198v2) | 5/5 | 5/5 | 5/5 | 5/5 | 5/5 |
| [LIR](https://arxiv.org/abs/2611.08788v1) | 0/8 | 8/8 | 0/8 | 8/8 | 8/8 |
| [CB-GVAE](https://arxiv.org/abs/2610.34227v1) | 5/5 | 5/5 | 5/5 | 5/5 | 5/5 |
| [Directo](https://arxiv.org/abs/2506.16404v3) | 5/5 | 5/5 | 5/5 | 5/5 | 5/5 |
| [PolyGraph Discrepancy](https://arxiv.org/abs/2510.06122v2) | 4/4 | 4/4 | 4/4 | 4/4 | 4/4 |
| [GraphRCG](https://arxiv.org/abs/2403.01071v2) | 4/4 | 4/4 | 4/4 | 4/4 | 4/4 |
| [SNACK](https://arxiv.org/abs/2610.19781v3) | 5/5 | 5/5 | 0/5 | 5/5 | 5/5 |
| **Total** | **32/40** | **40/40** | **27/40** | **40/40** | **40/40** |

## Secondary check on three more papers

The three additional tables were tested on the header task after the primary comparison. Their scores are reported separately.

### Qwen3 0.6B

| Paper | Baseline | Preference | Ontology | Preference → ontology | Ontology → preference |
| --- | ---: | ---: | ---: | ---: | ---: |
| [SparseDiff](https://arxiv.org/abs/2311.02142v2) | 4/4 | 4/4 | 4/4 | 4/4 | 4/4 |
| [G2PT](https://arxiv.org/abs/2501.01073v2) | 0/4 | 4/4 | 0/4 | 4/4 | 4/4 |
| [SID and CID](https://arxiv.org/abs/2503.21592v2) | 5/5 | 5/5 | 0/5 | 0/5 | 0/5 |
| **Total** | **9/13** | **13/13** | **4/13** | **8/13** | **8/13** |

### Qwen3 1.7B

| Paper | Baseline | Preference | Ontology | Preference → ontology | Ontology → preference |
| --- | ---: | ---: | ---: | ---: | ---: |
| [SparseDiff](https://arxiv.org/abs/2311.02142v2) | 0/4 | 4/4 | 0/4 | 4/4 | 4/4 |
| [G2PT](https://arxiv.org/abs/2501.01073v2) | 4/4 | 4/4 | 4/4 | 4/4 | 4/4 |
| [SID and CID](https://arxiv.org/abs/2503.21592v2) | 5/5 | 5/5 | 5/5 | 5/5 | 5/5 |
| **Total** | **9/13** | **13/13** | **9/13** | **13/13** | **13/13** |

[CompleteTech LLC](https://www.complete.tech) · *Innovation at Every Integration*
