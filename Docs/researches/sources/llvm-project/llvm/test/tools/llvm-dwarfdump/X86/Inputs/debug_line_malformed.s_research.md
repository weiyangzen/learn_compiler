# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/Inputs/debug_line_malformed.s

Source group: `group-006997-75fd351070bb`
Grouped report: `Docs/researches/groups/group-006997-75fd351070bb_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/Inputs/debug_line_malformed.s`
Comprehensive malformed `.debug_line` corpus for parser robustness. It packs many independent units: valid leading/trailing tables, unsupported versions 0/1, malformed v5 directory/file tables, short/over-long prologues, incorrect extended opcode lengths, missing `end_sequence`, truncated MD5 metadata, zero opcode base, unterminated include/file tables, and truncated opcodes past unit end. Integration role is negative testing for line-table recovery so dwarfdump can diagnose and continue scanning later units. Main risk is maintenance cost: each case is position-sensitive and relies on exact parser error boundaries.
