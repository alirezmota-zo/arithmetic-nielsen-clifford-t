# Arithmetic Nielsen theory and exact two-way entanglement conversion

**Revision of 26 December 2026.** The four-dimensional one-way obstruction in Arithmetic Nielsen is the starting example of [ArithmeticTwoWay](ArithmeticTwoWay.pdf), which constructs the two-stage protocol. The equal-spectrum separation concerns a different pair. The companion receives only the byline, dedication and disclosure update.

**Ali Reza Motavalli** · Independent researcher · Unrefereed research preprints

## Exact Clifford–T entanglement conversion can require two-way classical communication

27 December 2026 · [PDF](ArithmeticTwoWay.pdf) · [LaTeX source](ArithmeticTwoWay.tex) · [Reproducibility archive](ArithmeticTwoWay-source-and-checks.zip) · [ORCID](https://orcid.org/0009-0002-7640-125X)

The explicit strict-majorization four-dimensional pair in the earlier paper is now resolved: it admits a finite two-stage deterministic exact Clifford–T protocol with opposite communication directions (and hence a separable instrument), yet no finite one-way protocol in either orientation, even with an arbitrary normalized rectangular exact-return pure coefficient-ring catalyst. Hermitian reduced-Gram ranks modulo a conjugation-stable prime over seven identify the obstruction; tensoring with normalized Bell states extends the separation to all local dimensions $2^n$, for n ≥ 2.

The 27 December revision clarifies the coefficient ring in the two-way paper. Both parties' refined Kraus matrices have entries in the ring. For inputs over the ring, the unnormalized branch amplitudes stay in it. Normalizing a branch can introduce amplitudes outside it. Each successful branch gives the specified target density after normalization.

The companion archive includes 126 accepted Lean modules, strict compilation and native kernel replay receipts, exact integer certificates and reproducibility instructions. The formalized endpoints cover named-wire physical instruments, clean ancillary synthesis, catalyst padding and local-tree flattening. The chronological rearrangement of a one-way protocol is a written proof, not a general compiler for arbitrary interleaved LOCC syntax.

## Arithmetic Nielsen conversion: decidability for qubits and higher-dimensional structure

25 December 2026 · [PDF](ArithmeticNielsen.pdf) · [LaTeX source](ArithmeticNielsen.tex) · [Reproducibility archive](ArithmeticNielsen-source-and-checks.zip) · [Verification scope](VERIFICATION.md)

Nielsen's majorization theorem characterizes deterministic bipartite pure-state conversion by unrestricted local operations and classical communication. Exact Clifford+T gate restrictions introduce arithmetic obstructions even when all majorization inequalities are strict. This paper studies normalized pure-state coefficient matrices over the Clifford+T coefficient ring.

## Principal results

- **Complete two-qubit decision.** Existence of a finite deterministic exact Clifford+T LOCC protocol with arbitrary clean local ancillary qubits, adaptive communication and refined computational measurements and discards is decidable. The nonuniform equal-spectrum case uses stable rectangular-code equivalence, a finite quotient of local projective lattice trees, and an upward-closed scalar-ideal-budget recursion.
- **Strict-interior classification.** For full-rank two-qubit pairs strictly majorized at both real embeddings, ring SEP, one-way LOCC and arbitrary finite LOCC coincide and are characterized by determinant and centered-Gram ideal inclusions. In higher full-rank qubit dimensions there are terminating arithmetic-module decisions for strict-interior SEP and one-way LOCC; an additional unimodular-source result covers arbitrary finite LOCC under the stated strictness hypothesis.
- **Explicit separation.** A nonuniform equal-spectrum two-qubit pair admits an exact six-branch complete ring SEP instrument, but no finite deterministic exact Clifford+T LOCC protocol, even with arbitrary clean local ancillas. The proof uses terminal row-lattice locking throughout a hypothetical finite protocol and incompatible odd-prime unitary-intertwiner conditions.
- **A higher-dimensional obstruction.** An explicit full-rank four-dimensional pair satisfies all proper majorization inequalities strictly at both real embeddings, has identical odd-place coefficient Smith ideals, and has unit centered-Gram ideals, yet no deterministic exact one-way LOCC protocol exists in either orientation. The obstruction is incompatible Hermitian null-line isotropy modulo a conjugation-stable prime over seven. The companion above constructs an exact two-way protocol for this same pair and proves the catalyst-resistant one-way obstruction.

These are finite exact conversion results in the stated gate-ring model, not results on approximate conversion or unrestricted complex-valued LOCC. The complete decision theorem is specific to two-qubit inputs; no general higher-dimensional two-way classification or practical complexity bound is claimed.

## Verification and reproducibility

The archive contains the exact manuscript source, nine Lean 4.28 modules with strict compilation and native kernel replay receipts, and three standard-library Python exact arithmetic checks. The 35 printed principal declaration inventories use only standard Lean axioms. The checks cover finite matrix, ideal-module and order-theoretic components, including the explicit integer SEP and residue-kernel certificates; the global arithmetic decision, strong approximation and exact synthesis bridges are written proofs or cited classical results, not end-to-end Lean verification.

See [VERIFICATION.md](VERIFICATION.md) and the archive's instructions for the pinned compiler and Mathlib versions, precise theorem map and reproduction commands. [SHA256SUMS](SHA256SUMS) identifies the exact repository files.

## Author contribution and assistance

**Use of AI.** The author contributed to problem selection, critical interrogation of intermediate arguments, and the direction of solution strategies. OpenAI ChatGPT assisted with mathematical development, computation, formalization and drafting. Google Gemini assisted with mathematical critique of both original manuscripts and refinement of the Arithmetic Nielsen study. OpenAI Codex assisted with the editorial revisions, citation review, clarification of branch normalization and typesetting.

Original materials are licensed under CC BY 4.0; see [LICENSE](LICENSE).

## Revision record

The [26 December record](REVISION-2026-12-26.md) describes that revision. The 27 December clarification concerns the two-way paper. Its Lean sources and replay records are unchanged.

---

[Voluntary gifts](https://alirezmota-zo.github.io/donate)
