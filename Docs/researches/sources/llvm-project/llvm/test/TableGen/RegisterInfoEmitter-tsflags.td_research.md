# Research: sources/llvm-project/llvm/test/TableGen/RegisterInfoEmitter-tsflags.td

Source group: `group-006991-68423cbea2bd`
Grouped report: `Docs/researches/groups/group-006991-68423cbea2bd_research.md`

## `sources/llvm-project/llvm/test/TableGen/RegisterInfoEmitter-tsflags.td`
Purpose: tests target-defined register-class `TSFlags` packing. Important symbols are `MyClass` bitfields `A` and `B`, classes `MyRegs`, `SRegs`, `DRegs`, `SDRegs`; dependency is register-info generation. Integration role: checks bitfield placement into emitted `TargetRegisterClass` descriptors. Risk/study note: this is the register-class analogue of instruction `TSFlags` packing tests.
