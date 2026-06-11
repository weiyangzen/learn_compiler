# Research: sources/llvm-project/llvm/test/tools/llvm-ir2vec/bindings/ir2vec-getFuncEmb.py

Source group: `group-007003-966ce0bcd79e`
Grouped report: `Docs/researches/groups/group-007003-966ce0bcd79e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-ir2vec/bindings/ir2vec-getFuncEmb.py`
Purpose: Python binding test for single-function embedding lookup through `getFuncEmb("add")`. It verifies both the success path (`[38.0, 40.0, 42.0]`) and the missing-function error contract (`ValueError`). Dependencies and setup mirror the rest of the binding tests: vocab load, symbolic mode init, input IR, and `FileCheck`. Integration role: this is the narrow API-level check for function-to-vector retrieval. Risk/study note: it covers lookup semantics, not vector dimensionality negotiation or alternate modes.
