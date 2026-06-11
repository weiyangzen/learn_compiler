# Research: sources/llvm-project/llvm/unittests/BinaryFormat/MachOTest.cpp

Source group: `group-007230-3c860c1e9d1a`
Grouped report: `Docs/researches/groups/group-007230-3c860c1e9d1a_research.md`

## `sources/llvm-project/llvm/unittests/BinaryFormat/MachOTest.cpp`
- Purpose: validates Mach-O header/load-command parsing assumptions and target-triple to CPU type/subtype encoding, including pointer-auth ABI packing for `arm64e`.
- Important symbols: `MAYBE_UnalignedLC`, `MachO::getCPUType`, `MachO::getCPUSubType`, `swapStruct`, and the `CPU_TYPE_*` / `CPU_SUBTYPE_*` constants.
- Dependencies: `llvm/BinaryFormat/MachO.h`, `llvm/TargetParser/Triple.h`, and host endianness utilities.
- Integration role: protects object-generation and object-inspection code that derives Mach-O architecture fields from `Triple`, and ensures encoded ptrauth subtype bits match policy.
- Risks/limits visible in tests: `UnalignedLC` is disabled on big-endian hosts due to UB/strict-alignment concerns; many assertions depend on exact error strings and exact numeric subtype encodings.
- Study notes: the subtype tests cover a broad ARM/Thumb family map, so this file is a practical reference for LLVM’s Mach-O architecture normalization rules.
