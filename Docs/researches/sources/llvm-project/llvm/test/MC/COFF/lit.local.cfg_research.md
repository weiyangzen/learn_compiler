# Research: sources/llvm-project/llvm/test/MC/COFF/lit.local.cfg

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/COFF/lit.local.cfg`
Purpose: lit gating/config for this COFF test directory. Important config is `config.unsupported = True` unless `"X86"` is in `config.root.targets`, plus `.py` suffix enablement; integration role is harness selection, with low risk beyond accidentally skipping/including the suite.
