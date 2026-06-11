# Research: sources/llvm-project/llvm/unittests/Target/AArch64/AddressingModes.cpp

Source group: `group-007264-958a6cbc09a4`
Grouped report: `Docs/researches/groups/group-007264-958a6cbc09a4_research.md`

## `sources/llvm-project/llvm/unittests/Target/AArch64/AddressingModes.cpp`
- Purpose: table-driven verification of `TargetLowering::isLegalAddressingMode` for AArch64 fixed-width and SVE scalable addressing forms.
- Important symbols/config: `AddrMode` helper fills `TargetLowering::AddrMode`; `Tests` covers base/global/base-reg/scale/immediate combinations, and `SVETests` adds `ScalableOffset`, element width, and scalable element count.
- Dependencies/integration: constructs `AArch64Subtarget`/`TargetLowering` from a real `TargetMachine`, uses explicit `DataLayout`, and synthesizes LLVM scalar/vector `Type` objects for legality queries.
- Risks/study notes: coverage is boundary-heavy, especially signed 9-bit offsets, scaled 12-bit immediates, and SVE vector-multiple offsets; invalid `BaseGV` and mixed fixed+scalable offset cases document rejection behavior.
