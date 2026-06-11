# Research: sources/llvm-project/llvm/test/tools/gold/X86/v1.12/lit.local.cfg

Source group: `group-006995-279afcb62dbd`
Grouped report: `Docs/researches/groups/group-006995-279afcb62dbd_research.md`

## `sources/llvm-project/llvm/test/tools/gold/X86/v1.12/lit.local.cfg`
Version-sensitive lit gate that probes `gold -v`, parses `GNU gold` major/minor numbers, and requires at least 1.12. The risk is subprocess or output-format variance.
