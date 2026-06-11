# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Exynos/double-sqrt.s

Source group: `group-007030-4adc437fe5d7`
Grouped report: `Docs/researches/groups/group-007030-4adc437fe5d7_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Exynos/double-sqrt.s`
Purpose: compares exact double `fsqrt` with a Newton-style sqrt construction built from reciprocal-sqrt refinement plus `fcmp/fcsel` zero handling. Key symbols are three `frsqrts` rounds, final multiply correction, and conditional select; `fcsel` is notably cheaper on M5 than M3/M4. Dependencies/integration: touches FP compare/select modeling in addition to refinement instructions. Risks/study notes: the explicit zero-case fixup means this test covers control-like FP dataflow, not just arithmetic.
