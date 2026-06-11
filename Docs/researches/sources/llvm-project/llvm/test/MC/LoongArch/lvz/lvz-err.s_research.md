# Research: sources/llvm-project/llvm/test/MC/LoongArch/lvz/lvz-err.s

Source group: `group-006917-cca969e988af`
Grouped report: `Docs/researches/groups/group-006917-cca969e988af_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lvz/lvz-err.s`
Negative tests for LoongArch LVZ hypervisor/guest CSR instructions: `gcsrrd`, `gcsrwr`, `gcsrxchg`, and `hvcl`. Purpose is operand validation and exact error text, including the special prohibition on `$r0/$r1` for `gcsrxchg`.
