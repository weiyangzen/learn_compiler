# Research: sources/llvm-project/llvm/test/tools/llvm-gsymutil/X86/elf-invalid-llvm-stmt-sequence.yaml

Source group: `group-007002-7091222c7ebe`
Grouped report: `Docs/researches/groups/group-007002-7091222c7ebe_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-gsymutil/X86/elf-invalid-llvm-stmt-sequence.yaml`
Purpose: checks that an invalid `DW_AT_LLVM_stmt_sequence` on a function DIE produces an error but does not block conversion of usable line entries. Important symbols are the lone subprogram `bar`, the bad stmt-sequence offset `0x2A`, and the line program that still provides two matching entries for addresses `0x1000` and `0x1010`. Dependencies are `yaml2obj`, `llvm-gsymutil`, and `FileCheck`; integration role is specifically the fallback path from sequence-guided line-table selection to broader matching when the sequence offset is bogus. Risk/study note: the asserted error text mentions both the bad offset and the number of matching line entries elsewhere, so diagnostics are part of the contract here.
