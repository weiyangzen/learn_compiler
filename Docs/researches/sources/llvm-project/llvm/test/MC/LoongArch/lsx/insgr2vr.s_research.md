# Research: sources/llvm-project/llvm/test/MC/LoongArch/lsx/insgr2vr.s

Source group: `group-006917-cca969e988af`
Grouped report: `Docs/researches/groups/group-006917-cca969e988af_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/insgr2vr.s`
Validates scalar GPR-to-vector insertion with indexed element selection: `vinsgr2vr.{b,h,w,d}`. Important detail: disassembly canonicalizes GPR numbers to ABI names (`$t8`, `$a1`, etc.), so this file checks both encoding and register-name presentation.
