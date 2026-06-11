# Research: sources/llvm-project/llvm/test/tools/llvm-ir2vec/bindings/ir2vec-getFuncEmbMap.py

Source group: `group-007003-966ce0bcd79e`
Grouped report: `Docs/researches/groups/group-007003-966ce0bcd79e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-ir2vec/bindings/ir2vec-getFuncEmbMap.py`
Purpose: tests bulk function embedding retrieval with `getFuncEmbMap()`. Important outputs are the sorted function names `add`, `conditional`, and `multiply`, each mapped to expected vectors; external declarations are implicitly excluded because only defined functions appear. Dependencies are the Python bindings, input IR, vocab JSON, and `FileCheck`. Integration role: verifies that the binding can enumerate a module-level embedding map, not just one-off lookups. Risk/study note: ordering is normalized in Python by `sorted(...)`, so the test intentionally avoids constraining native map iteration order.
