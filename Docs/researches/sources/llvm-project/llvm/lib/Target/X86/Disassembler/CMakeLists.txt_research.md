# Research: sources/llvm-project/llvm/lib/Target/X86/Disassembler/CMakeLists.txt

Source group: `group-006609-b94c37f28f75`
Grouped report: `Docs/researches/groups/group-006609-b94c37f28f75_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/Disassembler/CMakeLists.txt`
- Purpose: builds the standalone X86 disassembler component library `LLVMX86Disassembler`.
- Important configuration: compiles only `X86Disassembler.cpp`, links `MCDisassembler`, `Support`, and `X86Info`, and attaches the library to LLVM component `X86`.
- Integration role: this is the decode-side counterpart to the asm parser. While separate from `AsmParser`, both rely on shared target metadata (`X86Info`) and participate in the X86 MC toolchain.
- Study note: the minimal dependency list is a useful signal that disassembly is intentionally kept on MC/disassembler abstractions, unlike the parser which additionally depends on matcher generation, streamer emission, and asm-dialect logic.
- Risk: none visible in logic here, but build separation means parser/disassembler feature parity depends on shared target definitions rather than shared handwritten code.
