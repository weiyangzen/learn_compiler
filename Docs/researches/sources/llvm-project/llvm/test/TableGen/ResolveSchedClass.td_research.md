# Research: sources/llvm-project/llvm/test/TableGen/ResolveSchedClass.td

Source group: `group-006991-68423cbea2bd`
Grouped report: `Docs/researches/groups/group-006991-68423cbea2bd_research.md`

## `sources/llvm-project/llvm/test/TableGen/ResolveSchedClass.td`
Purpose: tests generated resolution logic for `SchedWriteVariant` and composite scheduling predicates. Important symbols are features `FeatureFoo/Bar`, resources `ResX0`, writes `SchedWriteResA`..`E`, predicate combiners `AllOfSchedPreds`, `AnyOfSchedPreds`, `NotSchedPred`, and `Variant`; dependency is subtarget generation. Integration role: checks both MC-layer and MachineInstr-layer resolver functions emit the expected ordered predicate chain and default fallback class. Risk/study note: good reference for how predicate combiners translate differently when MC-only predicates are present.
