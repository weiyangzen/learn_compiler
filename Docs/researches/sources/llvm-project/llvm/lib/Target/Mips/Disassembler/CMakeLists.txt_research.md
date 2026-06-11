# Research: sources/llvm-project/llvm/lib/Target/Mips/Disassembler/CMakeLists.txt

Source group: `group-006529-d6b735219a11`
Grouped report: `Docs/researches/groups/group-006529-d6b735219a11_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/Disassembler/CMakeLists.txt`
- Builds the disassembler-side MC library `LLVMMipsDisassembler` from `MipsDisassembler.cpp`.
- Linked only against MC-layer pieces: `MCDisassembler`, `MC`, `MipsInfo`, `Support`, which confirms this code lives below codegen and above raw target metadata.
- Added to the `Mips` component so target registration can discover it through standard LLVM MC initialization.
- Study note: useful as the boundary showing disassembly is isolated from `MipsCodeGen`; runtime decoder logic is expected to be fully table/MC driven.
