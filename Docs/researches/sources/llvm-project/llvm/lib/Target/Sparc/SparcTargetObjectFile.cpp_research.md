# Research: sources/llvm-project/llvm/lib/Target/Sparc/SparcTargetObjectFile.cpp

Source group: `group-006588-d613f749fc85`
Grouped report: `Docs/researches/groups/group-006588-d613f749fc85_research.md`

## `sources/llvm-project/llvm/lib/Target/Sparc/SparcTargetObjectFile.cpp`
Purpose: customizes SPARC ELF object-file lowering for typeinfo references used in EH data.

Important symbols/configuration: `getTTypeGlobalReference` special-cases `DW_EH_PE_pcrel` to create or record a `.DW.stub` symbol and return an `MCSpecifierExpr` with `ELF::R_SPARC_DISP32`. Non-PC-relative cases delegate to the generic ELF implementation.

Dependencies/integration: depends on `MachineModuleInfoELF`, stub emission bookkeeping, `TargetMachine::getSymbol`, and ELF relocation definitions. It is part of object emission, not instruction selection.

Risks: pcrel EH/typeinfo references rely on stub creation side effects in `MachineModuleInfoELF`; mismatches here would show up as linker/exception metadata failures rather than obvious codegen errors.

Study notes: this is one of the few places where SPARC backend customizes relocation flavor directly for C++ EH metadata.
