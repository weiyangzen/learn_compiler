# Research: sources/llvm-project/llvm/unittests/Transforms/Scalar/LICMTest.cpp

Source group: `group-007268-f58f5881dc01`
Grouped report: `Docs/researches/groups/group-007268-f58f5881dc01_research.md`

## `sources/llvm-project/llvm/unittests/Transforms/Scalar/LICMTest.cpp`
Purpose: regression test that LICM hoisting properly invalidates `ScalarEvolution` state.

Important symbols: full pass-manager setup via `PassBuilder`, parsed pipeline string `require<opt-remark-emit>,loop-mssa(licm)`, and explicit `ScalarEvolution` queries before/after running the pipeline. The test hoists an `!invariant.load`, checks the cached SCEV block disposition before hoisting, then verifies the post-LICM result is already correct and unchanged by an extra `SE.forgetValue`.

Dependencies/integration: depends on `ScalarEvolution`, `LICM`, parser, pass manager, and `Succeeded()` testing support. Integration role is to lock down analysis invalidation correctness rather than LICM profitability.

Risks: this test assumes a specific hoisting outcome and exact block placement (`EntryBB.getFirstNonPHIIt()`), so structural LICM changes could break it. It also depends on MemorySSA-enabled LICM via the parsed pipeline.

Study notes: the core invariant is not just that LICM hoists the load, but that `ScalarEvolution` does not keep stale dominance info afterward. This is a good example of analysis/pass interaction testing rather than transform-only testing.
