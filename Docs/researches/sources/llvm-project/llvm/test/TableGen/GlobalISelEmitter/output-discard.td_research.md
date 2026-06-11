# Research: sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/output-discard.td

Source group: `group-006991-68423cbea2bd`
Grouped report: `Docs/researches/groups/group-006991-68423cbea2bd_research.md`

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/output-discard.td`
Purpose: ensures extra explicit outputs in the selected instruction are treated as discarded dead defs. Important symbols are `ADD_CO` and the `Pat` mapping `add` to it; dependencies are standard GlobalISel includes. Integration role: checks the emitter synthesizes a temp reg for the unused flag result and marks it `Define|Dead` while reusing the root def for the meaningful result. Risk/study note: a compact example of dead-result materialization semantics.
