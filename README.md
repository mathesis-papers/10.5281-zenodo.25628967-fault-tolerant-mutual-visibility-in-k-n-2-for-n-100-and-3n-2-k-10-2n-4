# Fault-tolerant mutual visibility in K(n,2) for n ≥ 100 and 3n/2 < k+10 ≤ 2n−4 (Cicerone's Problem 1)

**Authors:** Haobo Ma, Wenlin Zhang

For the mutual part of Cicerone’s Problem 1 (arXiv:2612.20000v1, §6.3, p. 26), we determine the k-fault-tolerant mutual-visibility number of K(n,2) for n ≥ 100 and 3n/2 < k+10 ≤ 2n−4 by forcing a star among the omitted pairs. The minimum number of omissions is k+7+i, where i = min{3, max{0, 2k+17−3n}}. Below the upper endpoint, every maximum set avoids all pairs through some point. At the endpoint the unique exception up to relabelling omits the edges of the complete bipartite graph K₂,ₙ₋₂.

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.25628968](https://doi.org/10.5281/zenodo.25628968)
- Concept DOI: [https://doi.org/10.5281/zenodo.25628967](https://doi.org/10.5281/zenodo.25628967)
- License: CC-BY-4.0
- Version: 3
- Mathesis record: [cicerone-2026-kneser-post-subcubic-mutual](https://mathesis-omega-research.apps.chrono-ai.fun/papers/cicerone-2026-kneser-post-subcubic-mutual?version=3)

## How to cite

Haobo Ma, Wenlin Zhang (2026). Fault-tolerant mutual visibility in K(n,2) for n ≥ 100 and 3n/2 < k+10 ≤ 2n−4 (Cicerone's Problem 1). Mathesis, version 3. https://doi.org/10.5281/zenodo.25628968

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Theorem (s1) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/3679e2c8305650f2aea5ba53a2795e7acc715361/D5/S3/Combinatorics/Graph/Kneser/FaultVisibilityPostSubcubicMutual.lean) | No public receipt |
| Corollary (s2) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/3679e2c8305650f2aea5ba53a2795e7acc715361/D5/S3/Combinatorics/Graph/Kneser/FaultVisibilityPostSubcubicMutual.lean) | No public receipt |

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.
