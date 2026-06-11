# Research: sources/perfetto/src/protovm/test/sample_programs.h

Source group: `group-007492-03040ec2307f`
Grouped report: `Docs/researches/groups/group-007492-03040ec2307f_research.md`

## `sources/perfetto/src/protovm/test/sample_programs.h`
- Purpose: factory helpers for synthetic VM programs covering parser and VM scenarios.
- Key symbols: small instruction programs (`RegLoad`, abort-level variants, `Delete`, `Merge`, `Set`) plus full `IncrementalTraceInstructions()` implementing delete/merge/set patch application using register-backed keyed dst selection.
- Dependencies/integration: directly encodes generated protobuf `VmProgram` messages for tests; mirrors patterns later emitted by the compiler backend.
- Risks/study notes: aliasing-focused programs (`DelAliasedRoot`, `DelAliasedDstInside...`, `DelAndNestedDel`) encode parser safety invariants around deleting saved dst cursors; `IncrementalTraceInstructions` is the most important study artifact for understanding intended VM bytecode idioms.
