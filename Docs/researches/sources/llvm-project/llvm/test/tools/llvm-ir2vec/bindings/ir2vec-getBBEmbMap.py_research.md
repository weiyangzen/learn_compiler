# Research: sources/llvm-project/llvm/test/tools/llvm-ir2vec/bindings/ir2vec-getBBEmbMap.py

Source group: `group-007003-966ce0bcd79e`
Grouped report: `Docs/researches/groups/group-007003-966ce0bcd79e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-ir2vec/bindings/ir2vec-getBBEmbMap.py`
Purpose: Python binding test for `IR2VecTool.getBBEmbMap(function_name)`. Important symbols are `ir2vec.loadVocab`, `ir2vec.initEmbedding`, `IR2VecKind.Symbolic`, and the expected per-basic-block embeddings for `conditional`; it also asserts missing functions raise `ValueError`. Dependencies are the Python `ir2vec` module, an input `.ll` file, a test vocab JSON, and `FileCheck`. Integration role: validates that the binding returns a Python map of block names to array-like embeddings with stable numeric contents. Risk/study note: exact floating-point spellings make the test sensitive to embedding or serialization changes.
