# Research: sources/llvm-project/llvm/test/tools/llvm-mca/JSON/X86/lit.local.cfg

Source group: `group-007065-d556e715738f`
Grouped report: `Docs/researches/groups/group-007065-d556e715738f_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/JSON/X86/lit.local.cfg`
- Purpose: lit gating for the JSON/X86 test directory.
- Important visible logic: if `"X86"` is not present in `config.root.targets`, it sets `config.unsupported = True`.
- Integration/risk/study notes: this keeps the directory from running on builds without the X86 backend. It is intentionally minimal; any change in target naming conventions would affect the gate.
