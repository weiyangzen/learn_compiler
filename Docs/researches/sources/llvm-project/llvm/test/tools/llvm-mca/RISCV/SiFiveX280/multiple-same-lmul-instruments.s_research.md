# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/multiple-same-lmul-instruments.s

Source group: `group-007077-7e90e7ccafda`
Grouped report: `Docs/researches/groups/group-007077-7e90e7ccafda_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/multiple-same-lmul-instruments.s`
- Purpose: tests repeated identical LMUL directives and later LMUL changes in one stream.
- Important symbols/config: two `M1` directives keep `vadd/vsub` at `2.00`; later `M4` makes both ops `8.00`.
- Dependencies/integration: comment parser must tolerate repeated same-value instruments without resetting incorrectly.
- Risks/study notes: good idempotence test; it also shows the active LMUL persists beyond a single instruction until replaced.
