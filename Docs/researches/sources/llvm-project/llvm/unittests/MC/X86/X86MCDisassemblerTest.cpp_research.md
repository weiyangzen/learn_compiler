# Research: sources/llvm-project/llvm/unittests/MC/X86/X86MCDisassemblerTest.cpp

Source group: `group-007251-75935e83d3c2`
Grouped report: `Docs/researches/groups/group-007251-75935e83d3c2_research.md`

## `sources/llvm-project/llvm/unittests/MC/X86/X86MCDisassemblerTest.cpp`
- Purpose: validates metadata passed to `MCSymbolizer::tryAddingSymbolicOperand` by the x86 disassembler.
- Important symbols/configuration: `X86MCSymbolizerTest` records operand `Value`, byte `Offset`, `OpSize`, and instruction size. Test cases cover absolute addressing, indexed addressing, RIP-relative displacement normalization, implicit zero displacement size, and operand-size override interactions.
- Dependencies/integration/risk/study notes: this is not about textual decode but about operand annotation fidelity, which downstream symbolic disassembly depends on. Byte-offset/size calculations are easy to regress when instruction-decoder tables change.
