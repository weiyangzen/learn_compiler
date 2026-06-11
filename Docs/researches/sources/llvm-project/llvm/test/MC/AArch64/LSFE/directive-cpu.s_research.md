# Research: sources/llvm-project/llvm/test/MC/AArch64/LSFE/directive-cpu.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/LSFE/directive-cpu.s`
Positive `.cpu generic+lsfe` smoke test that `ldfadd` assembles once LSFE is enabled through the CPU string. This guards one more feature-entry path into the same backend capability. Risk is CPU alias table drift.
