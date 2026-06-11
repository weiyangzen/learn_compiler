# Research: sources/llvm-project/llvm/test/tools/llvm-lipo/Inputs/CPU10-slice.yaml

Source group: `group-007003-966ce0bcd79e`
Grouped report: `Docs/researches/groups/group-007003-966ce0bcd79e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-lipo/Inputs/CPU10-slice.yaml`
Purpose: rich single-slice Mach-O fixture for CPU type `0x0000000A`, likely used to test `llvm-lipo` reporting on uncommon architectures and full Mach-O metadata. Important structures include multiple segments, dyld info, bind/lazy-bind opcodes, export trie, UUID, `LC_MAIN`, and several symbols including `_maximum` and `_main`. Dependencies are Mach-O YAML parsing and lipo’s architecture/metadata inspection paths. Integration role: exercises handling of a realistic executable slice rather than a minimal object. Risk/study note: dense metadata makes it valuable for format coverage but fragile if tests depend on exact offsets or pretty-printing.
