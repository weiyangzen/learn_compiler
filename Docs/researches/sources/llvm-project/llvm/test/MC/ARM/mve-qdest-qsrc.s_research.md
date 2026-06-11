# Research: sources/llvm-project/llvm/test/MC/ARM/mve-qdest-qsrc.s

Source group: `group-006907-a657d6f9b833`
Grouped report: `Docs/researches/groups/group-006907-a657d6f9b833_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/mve-qdest-qsrc.s`
Purpose: exercises MVE instructions where both primary operands are vector registers, including FP converts (`vcvt*`), saturating dual multiply-add/subtract families (`vqdml*`, `vqrdml*`), complex multiply/add (`vcmul`, `vcadd`, `vhcadd`), widening/narrowing moves (`vqmov*`, `vmovn*`), and predicated aliases at the end. Dependencies/integration: it checks both encoding and semantic register-overlap constraints (`Qd` vs `Qn`/`Qm` identical allowed or forbidden depending on opcode), with FP-only forms hidden behind `CHECK-NOFP-NOT`; study notes should track which ops are early-clobber-like and which accept overlap.
