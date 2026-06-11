# Research: sources/llvm-project/llvm/lib/Target/SPIRV/MCTargetDesc/SPIRVInstPrinter.cpp

Source group: `group-006578-f79d87ec7df7`
Grouped report: `Docs/researches/groups/group-006578-f79d87ec7df7_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/MCTargetDesc/SPIRVInstPrinter.cpp`
- Purpose: prints `MCInst` objects as SPIR-V text assembly, with extensive custom handling for SPIR-V variadic encodings and symbolic operands.
- Key symbols: `printInst`, `printOperand`, `printStringImm`, `printOpDecorate`, `printOpExtInst`, `printUnknownType`, `printOpConstantVarOps`, `recordIntType`, `recordOpExtInstImport`; state maps `ExtInstSetIDs` and `IntTypeBitwidths`.
- Dependencies/integration: uses generated asm writer, `SPIRVBaseInfo` symbolic lookup helpers, `MCInstrDesc`, and SPIR-V-specific opcode knowledge to print textual forms accepted by tools such as `spirv-as`.
- Risks/study notes: correctness depends on operand ordering/flags established earlier, especially for unknown/custom variadic operands, 64-bit `OpSwitch` literals, string packing, and arbitrary-precision integer constants.
