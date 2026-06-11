# Research: sources/llvm-project/llvm/test/Object/Inputs/MachO/bind-negative-skip.yaml

Source group: `group-006986-b1835a1eca8f`
Grouped report: `Docs/researches/groups/group-006986-b1835a1eca8f_research.md`

## `sources/llvm-project/llvm/test/Object/Inputs/MachO/bind-negative-skip.yaml`
Purpose: raw Mach-O fixture designed to test dyld bind decoding when `BIND_OPCODE_DO_BIND_ULEB_TIMES_SKIPPING_ULEB` uses a negative skip (`0xFFFFFFFFFFFFFFF0`). Important configuration is the full arm64 executable layout, segmented sections, dyld info tables, export trie, symbol table, and especially the bind opcode stream. Risk/study note: negative-skip handling is parser-sensitive and easy to mishandle as unsigned arithmetic.
