# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8r-unsupported-inst.s

Source group: `group-006748-ff7283061e0a`
Grouped report: `Docs/researches/groups/group-006748-ff7283061e0a_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8r-unsupported-inst.s`
Cross-profile negative coverage showing `dcps3` and `smc` still work with `+el3`/`+v8a` but must be rejected under `+v8r` as requiring `el3`. This guards the architectural subset boundary for R-profile targets.
