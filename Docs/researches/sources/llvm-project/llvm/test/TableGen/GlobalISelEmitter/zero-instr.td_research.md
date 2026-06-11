# Research: sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/zero-instr.td

Source group: `group-006991-68423cbea2bd`
Grouped report: `Docs/researches/groups/group-006991-68423cbea2bd_research.md`

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/zero-instr.td`
Purpose: negative test for invalid zero-instruction output patterns. Important symbol is the `Pat` whose destination is raw `(i32 $src)` rather than a known leaf instruction; dependency is the GlobalISel emitter. Integration role: expects a warning that the destination pattern root is unknown. Risk/study note: this marks a hard structural constraint of destination DAGs.
