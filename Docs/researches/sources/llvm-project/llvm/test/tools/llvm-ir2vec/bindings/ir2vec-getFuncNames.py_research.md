# Research: sources/llvm-project/llvm/test/tools/llvm-ir2vec/bindings/ir2vec-getFuncNames.py

Source group: `group-007003-966ce0bcd79e`
Grouped report: `Docs/researches/groups/group-007003-966ce0bcd79e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-ir2vec/bindings/ir2vec-getFuncNames.py`
Purpose: tests function-name enumeration from the Python binding via `getFuncNames()`. The important behavior is inclusion of defined functions and explicit exclusion of `external_func` via `CHECK-NOT`. Dependencies are the same binding stack as neighboring tests. Integration role: this is the lightweight contract test for module introspection before embedding lookup. Risk/study note: it validates filtering semantics but not original declaration order.
