# FORM-20122: Complete Relational Characterization of Quantum-Group Equations (Nichita 2012)

[![Lean 4](https://img.shields.io/badge/Lean%204-v4.36.0-blue.svg)](https://lean-lang.org/) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25543102.svg)](https://doi.org/10.5281/zenodo.25543102)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![unsolved-science](https://img.shields.io/badge/unsolved--science-FORM--20122-informational.svg)](https://github.com/Okidoki9903/unsolved-science)
[![PR #5032](https://img.shields.io/badge/unsolved--science-PR%20%235032-brightgreen.svg)](https://github.com/Okidoki9903/unsolved-science/pull/5032)

## Target Open Problem

This directory contains a complete mathematical resolution and standalone Lean 4 formalization of the open problem posed in Section 4 (p. 36) of:

> Florin F. Nichita, "Introduction to the Yang-Baxter Equation with Open Problems", *Axioms*, Vol. 1, No. 1, pp. 33–37 (2012), DOI `10.3390/axioms1010033`.

Specifically, for an arbitrary set $`A`$ and binary relation $`R \subseteq A \times A`$, Formula (4) of Nichita (2012) defines the map $`S_R : A \times A \to A \times A`$ by
$`S_R(u, v) = (u, v)`$ if $`(u, v) \in R`$ and $`S_R(u, v) = (v, u)`$ if $`(u, v) \notin R`$.
Section 4 poses the study of solutions derived from relations for four further non-linear equations from Quantum Group Theory:
1. **Pentagonal equation** (standard and reversed forms),
2. **Long equation** (both commutation laws),
3. **Frobenius-separability (FS) equation** (standard and dual forms),
4. **Yang-Baxter systems (WXZ-systems)** (braid and QYBE forms).

## Main Results

For an arbitrary type $`\alpha`$ (finite or infinite), `RelationQuantumEquations.lean` proves exact necessary and sufficient characterizations for all four equations (along with Hobby–Nichita Theorem 1 for YBE/QYBE):

- **Pentagonal equation** (`pentagon_iff_eq_id`, `pentagonRev_iff_eq_id`): $`S_R`$ is a solution iff $`S_R = \mathrm{id}`$ (every off-diagonal pair belongs to $`R`$).
- **Long equation** (`long_iff_eq_id`): $`S_R`$ is a solution iff $`S_R = \mathrm{id}`$.
- **Frobenius-separability equation** (`fs_iff_id_or_twist`, `fsRev_iff_id_or_twist`): $`S_R`$ is a solution iff $`S_R = \mathrm{id}`$ or $`S_R = T`$ (the twist map).
- **Yang-Baxter systems** (`braidWX_iff_wxCond`, `braidXZ_iff_braidWX_op`, `braidYBSystem_iff`, `qYBSystem_iff`, `ybSystem_subset_inter`): Unlike the first three equations, relation-derived Yang-Baxter systems form a rich, non-trivial class completely characterized by the Hobby–Nichita conditions on $`R_W, R_Z`$, the five-clause relational condition `WXCond` on $`(R_W, R_X)`$, and its opposite-relation dual on $`(R_Z^{\mathrm{op}}, R_X^{\mathrm{op}})`$ (and via twist-complement $`R^\star`$ for QYBE systems).
- **Non-triviality witnesses**:
  - `witness3_is_braidYBSystem` & `witness3_X_not_YBE`: an explicit Yang-Baxter system on `Fin 3` with pairwise distinct maps where $`S_{R_X}`$ does not itself satisfy the Yang-Baxter equation.
  - `witness4_is_braidYBSystem` & `witness4_all_involutive`: an explicit bijective, involutive (all three relations symmetric) Yang-Baxter system on `Fin 4` where all three maps are pairwise distinct and none is $`\mathrm{id}`$ or $`T`$.

## Files

- `lean-toolchain`: pins `leanprover/lean4:v4.36.0`.
- `RelationQuantumEquations.lean`: standalone pure Lean 4 proof (`Init`-only, zero imports, zero custom axioms, 0 errors, 0 warnings).
- `verify_all.py`: portable stdlib-only Python verification and hygiene/axiom audit script.
- `REPORT.md`: full technical report, literature audit, and theorem inventory.

## Verification

```bash
python verify_all.py
```

Expected final output: `ALL CHECKS PASSED`.

## Citation

- **Version DOI (`v1.0.0`):** [10.5281/zenodo.25543102](https://doi.org/10.5281/zenodo.25543102)
- **Concept DOI (all versions):** [10.5281/zenodo.25543101](https://doi.org/10.5281/zenodo.25543101)
- **Zenodo Record:** https://zenodo.org/record/25543102
