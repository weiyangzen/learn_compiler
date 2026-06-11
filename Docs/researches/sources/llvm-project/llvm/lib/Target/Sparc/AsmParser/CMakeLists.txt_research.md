# Research: sources/llvm-project/llvm/lib/Target/Sparc/AsmParser/CMakeLists.txt

Source group: `group-006585-93e6c6d16243`
Grouped report: `Docs/researches/groups/group-006585-93e6c6d16243_research.md`

## `sources/llvm-project/llvm/lib/Target/Sparc/AsmParser/CMakeLists.txt`
Purpose: build definition for the Sparc assembler parser component, unrelated to SPIR-V codegen but included in this manifest subset.

Important symbols/configuration: it builds `LLVMSparcAsmParser` from `SparcAsmParser.cpp`, links `MC`, `MCParser`, `SparcDesc`, `SparcInfo`, `Support`, and `TargetParser`, and adds it to the `Sparc` component.

Dependencies/integration role: this is standard LLVM per-target CMake wiring for the Sparc frontend/parser side.

Risks/study notes: no SPIR-V interaction is visible here; treat it as separate build-system context rather than shared backend logic.
