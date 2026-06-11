# Research: sources/llvm-project/llvm/lib/Transforms/IPO/BlockExtractor.cpp

Source group: `group-006645-7805dfa68b0a`
Grouped report: `Docs/researches/groups/group-006645-7805dfa68b0a_research.md`

## `sources/llvm-project/llvm/lib/Transforms/IPO/BlockExtractor.cpp`
- Purpose: extracts selected basic blocks into standalone functions, either from an in-memory group list or from a command-line file.
- Important symbols/configuration: hidden flags `-extract-blocks-file` and `-extract-blocks-erase-funcs`; helper `BlockExtractor` class with `loadFile()`, `splitLandingPadPreds()`, and `runOnModule()`; new-PM entrypoint `BlockExtractorPass::run`.
- Dependencies/integration: relies on `MemoryBuffer` for parsing block lists, CFG utilities like `SplitLandingPadPredecessors`, and `CodeExtractor`/`CodeExtractorAnalysisCache` for actual outlining. It operates at module scope but rewrites per-function CFG before extraction.
- Risks/study notes: input validation is strict and fatal on malformed names; extraction assumes `BBs[0]` exists in each group; invoke unwind destinations are force-added to extraction sets; optional body erasure rewrites all original functions with `deleteBody()` and then forces `ExternalLinkage`, which is a strong post-transform behavior.
