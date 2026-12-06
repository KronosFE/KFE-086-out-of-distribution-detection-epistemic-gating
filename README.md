# KFE-086: Out-of-Distribution Detection and Epistemic Gating for Autonomous Fusion Control: A Machine-Readable Extrapolation Ledger That Throttles Model Authority Beyond the Validated Envelope

- **Paper:** [10.5281/zenodo.24546916](https://doi.org/10.5281/zenodo.24546916)
- **Author:** P. I. Ford, Kronos Fusion Energy ([ORCID 0000-0003-0395-1752](https://orcid.org/0000-0003-0395-1752))
- **Published:** 3 December 2026
- **Collection:** Kronos Fusion Energy, Dec 2026 Edition ([10.5281/zenodo.24852053](https://doi.org/10.5281/zenodo.24852053))
- **Code:** [kronos-ml](https://github.com/KronosFE/kronos-ml), the KODEX code family
- **Licenses:** code Apache-2.0; data, figures and text CC-BY-4.0

## Abstract

> A learned controller extrapolates smoothly and confidently into regions where it has no evidence, and in a nuclear system that confident wrongness off-distribution is the dominant failure mode. The safeguard is not a better model but an honest one: a controller that measures the boundary of its own competence in real time and refuses authority beyond it. This record formalises the epistemic-gating layer of the Kronos autonomous fusion controller and reduces it to a set of computable inequalities. The plant state is scored against a mapped validated envelope, a nine-point design-closure grid spanning fusion gain Q 2.735 to 3.460 and fusion power 58.6 to 118.9 MW with all physics gates satisfied and the frozen design point (Q 3.076, P_fus 85.04 MW) interior, by two complementary detectors: a reconstruction and feature-space out-of-distribution score and a machine-readable extrapolation ledger resolved across a nine-device breeder-and-burner post-diction base. Authority is proportioned to calibrated epistemic uncertainty, decomposed from aleatoric noise through a deep-ensemble total-variance law and wrapped in a distribution-free conformal coverage guarantee; the guarded confinement model carries a posterior H98 = 1.007 plus or minus 0.030, and the verification suite discharges 19 of 19 formal anchors. A single composite rule, the authority ceiling is the minimum of the out-of-distribution, ledger and uncertainty gates, throttles the learned controller smoothly toward a deterministic control-barrier floor as the operating point approaches, and then leaves, the envelope. The one honest gate, tightening the reconstruction threshold against machine diagnostics rather than the twin's validated distribution, is deferred to first operating hours, and the gate is conservative by construction in the interim. The breeder (Hyperion) has a fuel mission and makes no net-electricity claim; the companion burner is a separate machine, and the two magnets are held distinct. Public baseline only: no financial, supply-chain, or intellectual-property content, and no economic quantity is computed anywhere.

## What is in this repository

| Path | Contents |
|---|---|
| [`out-of-distribution-detection-and-epistemic-gating-for.pdf`](out-of-distribution-detection-and-epistemic-gating-for.pdf) | The paper, print-clean PDF |
| [`out-of-distribution-detection-and-epistemic-gating-for.html`](out-of-distribution-detection-and-epistemic-gating-for.html) | The paper as a self-contained web page ([read it online](https://kronosfe.github.io/Publications/KFE-086%20%E2%80%94%20out-of-distribution-detection-and-epistemic-gating-for-/out-of-distribution-detection-and-epistemic-gating-for.html)) |
| [`KFE-086_package/`](KFE-086_package) | The data and code package: `data/`, `inputs/`, `scripts/`, `figures/`, a README, reproduction notes, provenance, data dictionary and SHA-256 checksums |
| `KFE-086_share.png` | Share image |
| `CITATION.cff` | Citation metadata (GitHub: Cite this repository) |
| `LICENSE` | Apache License 2.0 for the code; data, figures and text are CC-BY-4.0 ([`KFE-086_LICENSE-DATA`](KFE-086_package/KFE-086_LICENSE-DATA)) |

## Reproduce

```bash
cd KFE-086_package
sh KFE-086_verify.sh       # check every file against its SHA-256 checksum
sh KFE-086_reproduce.sh    # regenerate the figures from data/ and re-run the public-canon check
```

Environment, dependencies and expected outputs: [`KFE-086_REPRODUCE.md`](KFE-086_package/KFE-086_REPRODUCE.md).
Provenance and validation: [`KFE-086_PROVENANCE.md`](KFE-086_package/KFE-086_PROVENANCE.md).
Field definitions: [`KFE-086_DATA_DICTIONARY.md`](KFE-086_package/KFE-086_DATA_DICTIONARY.md).

## Cite

Ford, P. I. (2026). *Out-of-Distribution Detection and Epistemic Gating for Autonomous Fusion Control: A Machine-Readable Extrapolation Ledger That Throttles Model Authority Beyond the Validated Envelope*. Kronos Fusion Energy, Dec 2026 Edition. https://doi.org/10.5281/zenodo.24546916

## More from the edition

The other papers are in [KronosFE/Publications](https://github.com/KronosFE/Publications) and at
[kronosfusionenergy.com/publications](https://www.kronosfusionenergy.com/publications).
Kronos Fusion Energy is a family-owned American company; public enquiries go through
[kronosfusionenergy.com/contact](https://www.kronosfusionenergy.com/contact).
