# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/empty-CU.s

Source group: `group-006999-181a144dc947`
Grouped report: `Docs/researches/groups/group-006999-181a144dc947_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/empty-CU.s`
Purpose: negative test for malformed `.debug_info` / `.debug_abbrev`, expecting LEB128 decode failure and “Compilation unit without DIE.” Important configuration is the truncated abbrev table: the third end-of-markers byte is intentionally missing. Dependencies are Darwin object assembly and `llvm-dwarfdump --verify --debug-info`; integration role is parser/verifier robustness against incomplete abbreviation data. Risk: exact offsets and wording are layout-sensitive, so small encoder/parser changes can shift the checked diagnostics.
