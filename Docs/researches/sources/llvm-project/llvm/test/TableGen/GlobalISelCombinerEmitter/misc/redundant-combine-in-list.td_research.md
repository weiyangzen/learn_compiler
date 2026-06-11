# Research: sources/llvm-project/llvm/test/TableGen/GlobalISelCombinerEmitter/misc/redundant-combine-in-list.td

Source group: `group-006989-4ad8a5d7d638`
Grouped report: `Docs/researches/groups/group-006989-4ad8a5d7d638_research.md`

## `sources/llvm-project/llvm/test/TableGen/GlobalISelCombinerEmitter/misc/redundant-combine-in-list.td`
Purpose: warning regression for duplicate combine rules in a combiner/group list. `Foo` appears directly and through `FooBar`. Role: ensures the emitter skips repeated processing instead of crashing or duplicating output. Study note: this guards rule list hygiene.
