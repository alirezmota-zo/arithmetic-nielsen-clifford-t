# Arithmetic Nielsen conversion: decidability for qubits and higher-dimensional structure

**Ali Reza Motavalli** · Independent researcher · 25 December 2026 · Unrefereed research preprint

[Manuscript (PDF)](ArithmeticNielsen.pdf) · [LaTeX source](ArithmeticNielsen.tex) · [Reproducibility archive](ArithmeticNielsen-source-and-checks.zip) · [Verification scope](VERIFICATION.md) · [ORCID](https://orcid.org/0009-0002-7640-125X)

Nielsen's majorization theorem characterizes deterministic bipartite pure-state conversion by unrestricted local operations and classical communication. Exact Clifford+T gate restrictions introduce arithmetic obstructions even when all majorization inequalities are strict. This paper studies normalized pure-state coefficient matrices over the Clifford+T coefficient ring.

## Principal results

- **Complete two-qubit decision.** Existence of a finite deterministic exact Clifford+T LOCC protocol with arbitrary clean local ancillary qubits, adaptive communication and refined computational measurements and discards is decidable. The nonuniform equal-spectrum case uses stable rectangular-code equivalence, a finite quotient of local projective lattice trees, and an upward-closed scalar-ideal-budget recursion.
- **Strict-interior classification.** For full-rank two-qubit pairs strictly majorized at both real embeddings, ring SEP, one-way LOCC and arbitrary finite LOCC coincide and are characterized by determinant and centered-Gram ideal inclusions. In higher full-rank qubit dimensions there are terminating arithmetic-module decisions for strict-interior SEP and one-way LOCC; an additional unimodular-source result covers arbitrary finite LOCC under the stated strictness hypothesis.
- **Explicit separation.** A nonuniform equal-spectrum two-qubit pair admits an exact six-branch complete ring SEP instrument, but no finite deterministic exact Clifford+T LOCC protocol, even with arbitrary clean local ancillas. The proof uses terminal row-lattice locking throughout a hypothetical finite protocol and incompatible odd-prime unitary-intertwiner conditions.
- **A higher-dimensional obstruction.** An explicit full-rank four-dimensional pair satisfies all proper majorization inequalities strictly at both real embeddings, has identical odd-place coefficient Smith ideals, and has unit centered-Gram ideals, yet no deterministic exact one-way LOCC protocol exists in either orientation. The obstruction is incompatible Hermitian null-line isotropy modulo a conjugation-stable prime over seven. The result does not rule out arbitrary two-way LOCC or SEP for this pair.

These are finite exact conversion results in the stated gate-ring model, not results on approximate conversion or unrestricted complex-valued LOCC. The complete decision theorem is specific to two-qubit inputs; no general higher-dimensional two-way classification or practical complexity bound is claimed.

## Verification and reproducibility

The archive contains the exact manuscript source, nine Lean 4.28 modules with strict compilation and native kernel replay receipts, and three standard-library Python exact arithmetic checks. The 35 printed principal declaration inventories use only standard Lean axioms. The checks cover finite matrix, ideal-module and order-theoretic components, including the explicit integer SEP and residue-kernel certificates; the global arithmetic decision, strong approximation and exact synthesis bridges are written proofs or cited classical results, not end-to-end Lean verification.

See [VERIFICATION.md](VERIFICATION.md) and the archive's instructions for the pinned compiler and Mathlib versions, precise theorem map and reproduction commands. [SHA256SUMS](SHA256SUMS) identifies the exact repository files.

## Author contribution and assistance

The author contributed to problem selection, critical interrogation of intermediate arguments and direction of solution strategies. OpenAI ChatGPT assisted with mathematical development, computation, formalization and drafting; Google Gemini assisted with mathematical critique and refinement. This is an unrefereed research preprint; historical priority is not asserted.

Original materials are licensed under CC BY 4.0; see [LICENSE](LICENSE).
