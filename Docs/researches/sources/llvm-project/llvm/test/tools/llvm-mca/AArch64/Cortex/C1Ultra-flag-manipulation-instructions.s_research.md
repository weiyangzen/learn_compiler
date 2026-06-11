# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/C1Ultra-flag-manipulation-instructions.s

Source group: `group-007027-7b7c2089ca10`
Grouped report: `Docs/researches/groups/group-007027-7b7c2089ca10_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/C1Ultra-flag-manipulation-instructions.s`
- Purpose: tests flag-manipulation instructions and their side-effect classification on C1 Ultra.
- Configuration: unlike the pure input-driven tests, the instruction stream is inline (`setf8`, `setf16`, `rmif`, `cfinv`, `axflag`, `xaflag`), then checked through `llvm-mca -instruction-tables`.
- Important symbols/data: every instruction is modeled as 1 uOp, latency 1, throughput 1.00, and marked `HasSideEffects (U)`; resource pressure lands on scalar units `C1UUnitM0/M1` and `C1UUnitS0`..`S5`, not vector units.
- Dependencies/integration: validates that the C1 Ultra model treats flag-state instructions as architecturally visible side-effecting ops, which matters for MCA correctness and for backend schedule classes that should not look like ordinary arithmetic.
- Risks: side-effect flags are easy to regress if TableGen schedule classes are shared with non-flag ops; the even pressure across many scalar units suggests broad scheduling freedom, which could conceal modeling mistakes if the real hardware is more constrained.
- Study notes: this file is more about semantic classification than performance nuance; the strongest signal is that these ops are intentionally not treated as pure flagless integer ALU instructions.
