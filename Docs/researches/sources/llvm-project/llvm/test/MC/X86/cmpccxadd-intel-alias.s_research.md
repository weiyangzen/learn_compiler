# Research: sources/llvm-project/llvm/test/MC/X86/cmpccxadd-intel-alias.s

Source group: `group-006983-39f8604b52ff`
Grouped report: `Docs/researches/groups/group-006983-39f8604b52ff_research.md`

## `sources/llvm-project/llvm/test/MC/X86/cmpccxadd-intel-alias.s`
Purpose: Intel-syntax alias-normalization test for `cmpccxadd`. Important symbols/config: same alias/canonical pairs as the AT&T file, but using `dword ptr [rip], ecx, eax` syntax and Intel output mode. Integration role: ensures alias tables are independent of syntax front-end and that Intel printer canonicalizes to the same names; risk/study note: narrow addressing coverage by design.
