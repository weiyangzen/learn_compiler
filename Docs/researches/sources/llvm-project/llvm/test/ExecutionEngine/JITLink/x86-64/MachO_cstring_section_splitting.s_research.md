# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_cstring_section_splitting.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_cstring_section_splitting.s`
Purpose: verifies that Mach-O cstring sections split on null terminators, not symbol boundaries. `hook` references `l_str.1`, while surrounding literals and mid-string symbol `l_str.3` create dead blocks; checks count dead-stripped symbols and blocks. Integration role: literal-section graphification and dead stripping. Study note: anonymous start of `"defghi"` should remain a single block despite `l_str.3`.
