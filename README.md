# Fixed-purity Holevo minima extending Das et al. (2025): a spectral proof of the full-ONB conjecture after Theorem 3 in Section 3.2.1

**Authors:** Haobo Ma, Wenlin Zhang

Extending Das et al., Quantum 9, 1867 (2025), we prove their full-orthonormal-basis tomography conjecture immediately after Theorem 3 in Section 3.2.1 by completing their reduction in Section 5.4 after Figure 5: the Nagaoka-Hayashi bound is at most d+1 times the Holevo bound once the latter is minimized by the maximally mixed state. For full-rank states the same sharp bound holds for the optimal individual-measurement cost, improving Theorem 5 as well as Theorem 3. For identity weight and purity P, both ratios are at most (d^2+d-1-P)/m_d(P), where m_d(P)=d-P+sqrt((d-1)(dP-1)) is the exact minimum Holevo cost at that purity. The proof evaluates the spectral Holevo formula within established D-invariant theory and combines the feasible NH blocks of Das et al. with Scott's (2006) estimator variance formula. The maximum ratio is attained uniquely at the maximally mixed state. Greater purity need not give greater Holevo cost for individual full-rank states.

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.24408305](https://doi.org/10.5281/zenodo.24408305)
- Concept DOI: [https://doi.org/10.5281/zenodo.24408304](https://doi.org/10.5281/zenodo.24408304)
- License: CC-BY-4.0
- Version: 3
- Mathesis record: [das-et-al-2025-onb-tomography-holevo-ratio](https://mathesis-omega-research.apps.chrono-ai.fun/papers/das-et-al-2025-onb-tomography-holevo-ratio?version=3)

## How to cite

Haobo Ma, Wenlin Zhang (2026). Fixed-purity Holevo minima extending Das et al. (2025): a spectral proof of the full-ONB conjecture after Theorem 3 in Section 3.2.1. Mathesis, version 3. https://doi.org/10.5281/zenodo.24408305

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Theorem (s1) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/3d88df0f99ef3c8bfb034fa52be669b13746a844/D5/S3/Quantum/Measurements/OnbTomographyHolevoRatio.lean) | No public receipt |
| Lemma (s2) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/3d88df0f99ef3c8bfb034fa52be669b13746a844/D5/S3/Quantum/Measurements/OnbTomographyHolevoRatio.lean) | No public receipt |
| Corollary (s3) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/3d88df0f99ef3c8bfb034fa52be669b13746a844/D5/S3/Quantum/Measurements/OnbTomographyHolevoRatio.lean) | No public receipt |
| Corollary (s4) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/3d88df0f99ef3c8bfb034fa52be669b13746a844/D5/S3/Quantum/Measurements/OnbTomographyHolevoRatio.lean) | No public receipt |
| Corollary (s5) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/3d88df0f99ef3c8bfb034fa52be669b13746a844/D5/S3/Quantum/Measurements/OnbTomographyHolevoRatio.lean) | No public receipt |
| Corollary (s6) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/3d88df0f99ef3c8bfb034fa52be669b13746a844/D5/S3/Quantum/Measurements/OnbTomographyHolevoRatio.lean) | No public receipt |
| Corollary (s7) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/3d88df0f99ef3c8bfb034fa52be669b13746a844/D5/S3/Quantum/Measurements/OnbTomographyHolevoRatio.lean) | No public receipt |

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.
