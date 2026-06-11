# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_absolute_symbols.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_absolute_symbols.s`
Purpose: verifies both global and local Mach-O absolute defs can initialize exported data values correctly when linked from extra objects. `extra_files_anchor` forces materialization of helper-file symbols; checks assert the loaded 32-bit values `0x01234567` and `0x89ABCDEF`. Integration role: Mach-O absolute symbol resolution across object boundaries. Risk: only data-value observation is tested.
