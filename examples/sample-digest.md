# Example digest — efficient machine learning

> **Illustrative historical excerpt.** The paper and metadata are real; the reader is fictional. This example is not a current release or a completed announcement. Only one paper is shown to illustrate the layout, not a ranked survey of an entire batch. Submission date (17 July 2023) is verified; announcement date is not asserted. Do not advance coverage using this example.

## Quick reading guide

| Recommendation | Paper | Topic | Start here |
| --- | --- | --- | --- |
| rec 1 | [FlashAttention-2](https://arxiv.org/abs/2307.08691) | GPU-efficient exact attention | Section 1 and the abstract |

## Recommendation 1 — [FlashAttention-2: Faster Attention with Better Parallelism and Work Partitioning](https://arxiv.org/abs/2307.08691)

Tri Dao · `cs.LG` · arXiv:2307.08691 · **Read** · [PDF](https://arxiv.org/pdf/2307.08691) · [Zotero Web](https://www.zotero.org/save?q=https://arxiv.org/abs/2307.08691)

**Main result** — The paper proposes a reorganization of FlashAttention's exact attention algorithm to better exploit GPU arithmetic and parallelism, without resorting to approximate attention. It targets underutilization of the GPU when processing long sequences.

**Evidence** — The authors' measurements on A100 devices show roughly doubled performance relative to the original algorithm. The changes reduce non-matrix-multiplication work and redistribute computation among blocks and warps. These are empirical hardware-specific results, not a universal speed guarantee. See the [v1 PDF](https://arxiv.org/pdf/2307.08691v1).

**Connection to your work** — The fictional profile prioritizes exact attention, memory traffic and controlled performance evaluation. This work extends the [FlashAttention](https://arxiv.org/abs/2205.14135) reference from IO-aware tiling to more efficient parallel execution, providing a concrete comparison of algorithmic and hardware bottlenecks.

Try `deep rec 1` · `help` · [All commands (example profile)](research-profile.md#paper-commands)

Ratings: `++` / `+` / `-` / `--` · `+rec 1` or `rec 1 +`.

For metadata and PDF, open the paper in a browser and click Zotero Connector with Zotero running. When using Zotero Web, verify the PDF attachment separately.

## Coverage

| Category | Scope | Status |
| --- | --- | --- |
| cs.LG | Recommendations and complete list | Illustrative excerpt: one paper shown; full batch unverified |
| cs.CL | Recommendations only | Not screened for this historical example |

No batch is marked complete. A real digest reconciles all section counts with the official listings, scans the configured scope and includes only verified new additions.

## All new cs.LG papers (format excerpt)

### New primary submissions (example entry only; not official numbering)

1. **FlashAttention-2: Faster Attention with Better Parallelism and Work Partitioning** — [2307.08691](https://arxiv.org/abs/2307.08691) · `cs.LG` · Tri Dao (Princeton University; Stanford University, as listed on the v1 PDF title page).

### New cross-lists

Not assessed in this excerpt; a real digest gives the verified count and lists every eligible cross-list.
