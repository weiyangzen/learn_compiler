# Research: sources/llvm-project/llvm/test/MC/MachO/darwin-x86_64-no-personality.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/darwin-x86_64-no-personality.s`
Purpose: checks compact unwind encoding for ordinary frame-based x86_64 functions with no personality routine. Functions `__Z3barPi`, `__Z3foov`, and `_main` should all emit `0x01000000`-style compact encodings in `__compact_unwind`. Integration role: unwind metadata ABI coverage for the common no-exception-handler case.
