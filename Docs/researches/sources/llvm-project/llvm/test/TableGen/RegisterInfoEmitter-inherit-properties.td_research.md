# Research: sources/llvm-project/llvm/test/TableGen/RegisterInfoEmitter-inherit-properties.td

Source group: `group-006991-68423cbea2bd`
Grouped report: `Docs/researches/groups/group-006991-68423cbea2bd_research.md`

## `sources/llvm-project/llvm/test/TableGen/RegisterInfoEmitter-inherit-properties.td`
Purpose: tests inheritance of properties such as `TSFlags` into synthesized sub-register classes. Important symbols are `MyClass`, `AClass`, `BClass`, tuple classes `ARC2/BRC2/ABRC2`, `ARC3/BRC3/ABRC3`, and generated subreg indices `sub0/1/2`; dependency is register-info emitter. Integration role: verifies synthesized classes like `ARC3_with_sub0_sub1` inherit the right superclass chain and `TSFlags` from the correct source class, not the aggregate union class. Risk/study note: important for targets that encode semantic class bits in register-class flags.
