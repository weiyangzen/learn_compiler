# Research: sources/llvm-project/llvm/test/tools/llvm-ir2vec/bindings/ir2vec-initEmbedding.py

Source group: `group-007003-966ce0bcd79e`
Grouped report: `Docs/researches/groups/group-007003-966ce0bcd79e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-ir2vec/bindings/ir2vec-initEmbedding.py`
Purpose: broad API contract test for Python binding construction and argument validation. Important coverage includes `loadVocab` success, empty/nonexistent/malformed vocab failures, type errors for non-string paths, successful `initEmbedding`, invalid `mode` types, bad IR filenames, and missing/wrong-type `vocab` arguments. Dependencies include `tempfile` and `os` for malformed-vocab setup, plus the `ir2vec` binding and lit substitutions. Integration role: this is the primary defensive test for Python ABI surface and exception typing. Risk/study note: it specifies Python exception classes very tightly, so C++ binding error-mapping changes will break it.
