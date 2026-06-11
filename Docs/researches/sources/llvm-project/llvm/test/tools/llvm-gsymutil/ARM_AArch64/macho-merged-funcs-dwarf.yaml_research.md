# Research: sources/llvm-project/llvm/test/tools/llvm-gsymutil/ARM_AArch64/macho-merged-funcs-dwarf.yaml

Source group: `group-007002-7091222c7ebe`
Grouped report: `Docs/researches/groups/group-007002-7091222c7ebe_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-gsymutil/ARM_AArch64/macho-merged-funcs-dwarf.yaml`
Purpose: verifies default pruning of merged functions versus retention under `--merged-functions` for a Mach-O dSYM where three distinct DWARF compile units point at the same code range. Important symbols are `_my_func_01`, `_my_func_02`, `_my_func_03`, all sharing address `0x248`, with separate line tables and compile-unit file paths; the comments include the original generation script using `ld64.lld --icf=all --keep-icf-stabs`. Dependencies are `yaml2obj`, `llvm-gsymutil`, and `FileCheck`; integration role is testing GSYM serialization of merged `FunctionInfo` records and merged-address lookup behavior with and without the merged-functions mode. Risk/study note: the file explicitly notes nondeterminism in which identical function becomes the primary record, so checks only assert structure, not exact primary-name selection.
