# Research: sources/llvm-project/llvm/test/MC/ARM/mve-reductions-fp.s

Source group: `group-006907-a657d6f9b833`
Grouped report: `Docs/researches/groups/group-006907-a657d6f9b833_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/mve-reductions-fp.s`
Purpose: validates floating-point MVE reduction instructions `vminnmv/vminnmav/vmaxnmv/vmaxnmav` and their predicated `t/e` suffixed forms in a VPT block. Dependencies/integration: all positive coverage requires `+mve.fp,+fp64`, while `CHECK-NOFP-NOT` and `ERROR-NOFP` make sure the non-FP assembler path never accepts them; the main study note is that this file is intentionally ordered so the VPT block comes last.
