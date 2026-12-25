# Reproducibility scope

Source and exact checks accompanying *Arithmetic Nielsen conversion: decidability for qubits and higher-dimensional structure*, Ali Reza Motavalli, 25 December 2026. This is an unrefereed preprint. 

- Lean 4.28.0, compiler commit 7e01a1bf5c70fc6167d49c345d3bf80596e9a79b.
- Mathlib revision 8f9d9cff6bd728b17a24e163c9402775d9e6a365.
- Nine sources freshly rebuilt from a clean source directory, using only the pinned Mathlib compiled dependencies; all nine strict/native kernel replays exited zero (lean/fresh-replay.log). All 35 printed principal declaration axiom inventories contain only standard axioms; no sorryAx.
- With Lean and matching Mathlib built/available, set LEAN_PATH to current lean/ directory followed by dependency compiled-library search path, then run:
```sh
cd lean
for n in GramContentMatrix GramCompletenessAction QubitLocalRotation EqualQubitAlgebra BudgetAntichainACC RectangularRowModule BudgetPredecessor ExplicitSEPArithmetic StrictD4Residue; do
    lean -j1 -DwarningAsError=true -o "$n.olean" "$n.lean" || exit 1
    leanchecker -v "$n" || exit 1
done
```
## Claim map

- GramContentMatrix: branch_centered_factor, branch_content_ideal, completeness_content.
- GramCompletenessAction: product_completeness_action and content_from_product_completeness. Actual coefficient-level product completeness and exact branch equations imply centered ideal inclusion, given explicit local cleared-inverse-factor hypotheses and sum of branch probabilities (Theorem 3.1).
- QubitLocalRotation: qRot_unit, qRot_clear, qRot_sum, qRot_source_combination. Actual integral-factor matrix identity, opposite rotation diagonal sum and exact three-orbit source reconstruction, supporting Theorem 7.1 under scalar divisibility and inverse hypotheses.
- EqualQubitAlgebra: traceless_square, traceless_anticommutator, equalSquare_sum_intertwines, opposite_anticommutator_intertwines, equal_branch_similitude. Actual matrix identities supporting rational equal-spectrum branch construction (Section 10.2).
- BudgetAntichainACC: finite_upper_basis, upper_chain_stabilizes, budget_state_ACC. Finite valuation-coordinate products, upper-set basis and ascending-chain stabilization, including finite-indexed state families.
- RectangularRowModule: rowModule_mul_le, rowModule_sum_le, rectangular_row_join. Actual rectangular row-module join from complete Kraus equations over arbitrary finite padded dimensions and finite branch labels, with explicit adjoints; supports Lemma 11.2.
- BudgetPredecessor: budget_pred_iff, budget_actual_necessity. Exact coordinatewise min/max finite-list predecessor inequalities and necessity under increasing child valuations, supporting equation (3) of Section 12.5.
- ExplicitSEPArithmetic: actual integer 2×2 Gram and contact-vector identities and final six-branch scalar-weight completeness identity, supporting the explicit equal-spectrum SEP witness.
- StrictD4Residue: actual left and right matrix-vector zero identities over ZMod 7; squared norms X=5, Y=0; nonzero coordinates; nonzero 3×3 minors. These certify the finite matrix facts, not the F49 extension, Hermitian similitude, or LOCC obstruction proof.
- Strong approximation, Witt extension, Hermitian complement structure, Hensel spectral frames, localized inverse specialization, global module membership, exact synthesis, CM S-unit computation and finite residue reduction, local field decision, tree geometry, global torus orbit enumeration, full ring ideal partition and positive rounding, deterministic code construction and all other steps are written proofs or cited classical prerequisites, not fully formalized here. The nine modules check actual finite algebra/order components but do not constitute end-to-end machine verification of the arbitrary-ancilla decision theorem.

## Exact arithmetic
```sh
python3 -B -IS checks/verify_strict_gram_content.py
```
Integer Gaussian arithmetic, no third-party packages. Verifies normalization, determinant unit association, strict determinant ordering, odd Smith and modulo-3 Gram contrast for Proposition 3.2.

```sh
python3 -I -B checks/verify_equal_spectrum_sep_not_locc.py
python3 -I -B checks/check_strict_d4.py
```
The first new standard-library script verifies the exact HT power residues, nonuniform common spectrum, six-term arithmetic completeness, and slope-residue conditions. The second verifies the four-dimensional witness's integer norm, determinant, minor Smith gcds, centered-Gram gcds, strict majorization via rational interval sign brackets, and left/right residue kernels. These exact finite checks do not formalize the written projective locking and one-way impossibility arguments. The executable scripts are not a general implementation of the reachability algorithm.
