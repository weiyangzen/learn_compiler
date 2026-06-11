# Research: sources/llvm-project/llvm/utils/TableGen/RegisterInfoEmitter.cpp

Source group: `group-007283-8c4f98be7ae5`
Grouped report: `Docs/researches/groups/group-007283-8c4f98be7ae5_research.md`

## `sources/llvm-project/llvm/utils/TableGen/RegisterInfoEmitter.cpp`
- Purpose: `-gen-register-info` multifile backend generating register enums, MC register descriptors, target register classes/info, DWARF mappings, pressure-set data, subregister composition helpers, and callee-saved masks.
- Important symbols/configuration: `RegisterInfoEmitter`, CLI flag `RegisterInfoDebug`, staged outputs `runEnums()`, `runMCDesc()`, `runTargetHeader()`, `runTargetDesc()`, plus helpers `EmitRegMappingTables()`, `EmitRegMapping()`, `EmitRegUnitPressure()`, `emitComposeSubRegIndices()`, `emitComposeSubRegIndexLaneMask()`, `debugDump()`.
- Dependencies: `CodeGenRegBank`, `CodeGenHwModes`, `SequenceToOffsetTable`, `SetTheory`, `LaneBitmask`, `MVT`, many LLVM ADT containers; constructor calls `RegBank.computeDerivedInfo()`.
- Integration role: returns four generated files: `Enums.inc`, `MCDesc.inc`, `Header.inc`, `TargetDesc.inc`; these define `MCRegisterInfo` tables/init, `TargetRegisterInfo` subclass overrides, register-class instances, mapping tables, and register category helpers.
- Risks: many encodings assume 16-bit/packed-table limits; duplicate DWARF assignments only warn; subregister composition tables can grow dense for complex targets; category-driven helpers return `false` when the corresponding category is absent.
- Study notes: sequence tables aggressively pool suffixes/offsets for subregs, superregs, regunits, and VT lists; callee-saved masks include `OtherPreserved` plus all constant physical registers; minimal physreg-class mapping and base-class mapping are emitted separately.
