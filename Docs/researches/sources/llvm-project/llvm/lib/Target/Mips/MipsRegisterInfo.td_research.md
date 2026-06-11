# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsRegisterInfo.td

Source group: `group-006538-e953a2b77c8c`
Grouped report: `Docs/researches/groups/group-006538-e953a2b77c8c_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsRegisterInfo.td`
This is the core TableGen register-file specification: subregister indices, physical register definitions, DWARF mappings, register classes, special-purpose/unallocatable classes, asm operand parser classes, register operands, and hwmode-selected pointer classes. It feeds generated register info, asm parsing, debug/unwind metadata, and class constraints; the main study areas are aliasing/subreg structure (`AFPR`, `ACCReg`, `MSA`), ABI-sensitive alt-orders for odd FP regs, and the large number of singleton/special classes that later C++ code assumes.
