# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/multiple-same-sew-instruments.s

Source group: `group-007077-7e90e7ccafda`
Grouped report: `Docs/researches/groups/group-007077-7e90e7ccafda_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/multiple-same-sew-instruments.s`
- Purpose: analogous persistence/idempotence test for SEW comments using expensive divides.
- Important symbols/config: repeated `SEW E64` keeps `vdiv.vv` and `vdivu.vv` at `128`; later `SEW E32` still checks `128` here.
- Dependencies/integration: combines LMUL and SEW instruments, plus signed/unsigned divide opcodes.
- Risks/study notes: stronger as a parser-state test than as a differential SEW-cost test, since the checked costs do not change across directives.
