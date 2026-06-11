# Research: sources/llvm-project/llvm/test/TableGen/FastISelEmitter.td

Source group: `group-006989-4ad8a5d7d638`
Grouped report: `Docs/researches/groups/group-006989-4ad8a5d7d638_research.md`

## `sources/llvm-project/llvm/test/TableGen/FastISelEmitter.td`
Purpose: regression for FastISel table generation with overlapping predicates and ignored instructions. Important defs are `ADD`, `ADD_M`, predicate `HasA`, and `FastISelShouldIgnore = 1` on the narrower-register-class variant. Role: ensures ignored instructions do not create duplicate predicate errors in FastISel emission. Risk/study note: this is a generator de-duplication test.
