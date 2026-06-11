# Research: sources/llvm-project/llvm/unittests/ADT/RewriteBufferTest.cpp

Source group: `group-007223-631ab1ac3b8f`
Grouped report: `Docs/researches/groups/group-007223-631ab1ac3b8f_research.md`

## `sources/llvm-project/llvm/unittests/ADT/RewriteBufferTest.cpp`
- Purpose: tests text rewrite composition in `RewriteBuffer`, especially interleaving removals with before/after insertions to synthesize tagged output.
- Important symbols/config: helper `writeOutput`, macro `EXPECT_OUTPUT`, and `tagRange` which inserts paired begin/end tags using `InsertTextAfter` and `InsertTextBefore`; one test is intentionally `DISABLED_..._XFAIL`.
- Dependencies/integration: depends on `llvm/ADT/RewriteBuffer.h` and `raw_string_ostream`; the tests operate on source-like text offsets rather than token-aware structures.
- Risks/study notes: the disabled test documents a specific offset-mapping bug when `RemoveText(..., removeLineIfEmpty=true)` records delta information using rewritten offsets instead of original-input offsets; that commentary is the most important research artifact in the file.
