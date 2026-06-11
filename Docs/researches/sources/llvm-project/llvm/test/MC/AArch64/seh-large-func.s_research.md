# Research: sources/llvm-project/llvm/test/MC/AArch64/seh-large-func.s

Source group: `group-006754-1bb56b82b8cf`
Grouped report: `Docs/researches/groups/group-006754-1bb56b82b8cf_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/seh-large-func.s`
Purpose: SEH coverage for large (>1 MB) Win64 ARM64 functions, including fragmented runtime function records and packed epilog cases.
Important symbols/configuration: two functions, `a` and `b`, with large `.rept` bodies; checks `.pdata` fragmentation labels like `$L.text_1`.
Dependencies/integration: validates unwind fragmentation, packed epilog encoding, and relocation emission for `.pdata`/`.xdata`.
Risks/study notes: key behavior is that one source function can produce multiple runtime-function entries when size limits are exceeded.
