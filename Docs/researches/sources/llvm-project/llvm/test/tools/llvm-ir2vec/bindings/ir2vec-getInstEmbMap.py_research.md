# Research: sources/llvm-project/llvm/test/tools/llvm-ir2vec/bindings/ir2vec-getInstEmbMap.py

Source group: `group-007003-966ce0bcd79e`
Grouped report: `Docs/researches/groups/group-007003-966ce0bcd79e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-ir2vec/bindings/ir2vec-getInstEmbMap.py`
Purpose: tests per-instruction embedding retrieval with `getInstEmbMap("add")`. Important outputs are instruction-string keys like `%sum = add i32 %a, %b` and `ret i32 %sum`, each paired with expected vectors, plus the `ValueError` path for unknown functions. Dependencies are the Python binding, IR parser, vocab, and `FileCheck`. Integration role: validates that instruction text is exposed as the map key and that instruction-level embeddings are materialized correctly. Risk/study note: using printed IR as map keys couples the API to LLVM textual formatting.
