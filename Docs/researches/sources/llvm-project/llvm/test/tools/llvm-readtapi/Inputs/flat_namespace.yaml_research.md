# Research: sources/llvm-project/llvm/test/tools/llvm-readtapi/Inputs/flat_namespace.yaml

Source group: `group-007188-5a70826af152`
Grouped report: `Docs/researches/groups/group-007188-5a70826af152_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readtapi/Inputs/flat_namespace.yaml`
- Purpose/integration: readtapi input fixture for a Mach-O dylib with rich dyld metadata, symbol/bind tables, stubs, GOT/lazy pointers, and one exported symbol.
- Key/risk/study: visible dependencies are multiple load commands (`LC_ID_DYLIB`, `LC_DYLD_INFO_ONLY`, `LC_LOAD_DYLIB`, `LC_FUNCTION_STARTS`, `LC_DATA_IN_CODE`), bind/lazy-bind opcode streams, and an export trie for `_foo`; this file is best studied as a linker-state fixture rather than a minimal ABI sample.
