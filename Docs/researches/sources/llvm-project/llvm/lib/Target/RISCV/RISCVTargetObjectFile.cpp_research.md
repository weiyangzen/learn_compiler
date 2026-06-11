# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVTargetObjectFile.cpp

Source group: `group-006576-f8f565473046`
Grouped report: `Docs/researches/groups/group-006576-f8f565473046_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVTargetObjectFile.cpp`
Purpose: RISC-V-specific object-file lowering for ELF and Mach-O, especially small-data/small-rodata placement and GOT/PLT relocation behavior.

Important symbols/configuration: `RISCVELFTargetObjectFile::Initialize` sets `PLTPCRelativeSpecifier = R_RISCV_PLT32`, enables GOTPCREL indirect symbol support, and creates `.sdata`, `.sbss`, `.srodata`, and `.srodata.cst{4,8,16,32}` sections. `isInSmallSection` uses `SSThreshold` with the GCC-compatible rule that zero-sized objects are not small. `isGlobalInSmallSection`, `SelectSectionForGlobal`, `getModuleMetadata`, `isConstantInSmallSection`, and `getSectionForConstant` implement placement policy. Mach-O overrides symbol naming to force linker-private rather than true private labels.

Dependencies: uses `RISCVMCObjectFileInfo`, ELF relocation enums, `TargetLoweringObjectFileELF/MachO`, module flags, and MC expression builders.

Integration role: controls emitted section names and relocation expressions, directly affecting ABI/layout compatibility and linker expectations. The small-data logic cooperates with GP-relative addressing conventions.

Risks: section-placement policy is ABI-sensitive. Explicit user sections override most heuristics, module flag `"SmallDataLimit"` changes behavior globally, and the large code model bypasses normal constant-section placement by forcing constant pools into text. Any mismatch with assembler/linker expectations would be user-visible.

Study notes: the main things to understand are the small-section eligibility rules, the uniqued `.sdata.*`/`.sbss.*` behavior under `-fdata-sections`, and why large code model constants are forced near text.
