# Research: sources/llvm-project/llvm/test/TableGen/predicate-patfags.td

Source group: `group-006993-337f4b75fc5c`
Grouped report: `Docs/researches/groups/group-006993-337f4b75fc5c_research.md`

## `sources/llvm-project/llvm/test/TableGen/predicate-patfags.td`
Purpose: verifies predicates on `PatFrag`/`PatFrags` with multiple pattern trees for both custom C++ predicates and builtin `HasOneUse`. Key symbols are `TGTmul24`, `TGTmul24_oneuse`, `G_TGT_MUL24`, `GINodeEquiv`, and `inst_mad24`; dependencies are target/global-isel support includes. Risks/study notes: matcher generators must duplicate predicate enforcement across intrinsic and node alternatives, and this test checks both emitted opcode checks and predicate lowering paths.
