# Research: sources/llvm-project/llvm/unittests/Analysis/TBAATest.cpp

Source group: `group-007229-10582b58f39a`
Grouped report: `Docs/researches/groups/group-007229-10582b58f39a_research.md`

## `sources/llvm-project/llvm/unittests/Analysis/TBAATest.cpp`
- Purpose: focused verifier/metadata tests for TBAA handling, especially rejection of old-style TBAA and safe behavior when merging incompatible struct-path tags.
- Important symbols:
  - `TBAATest` fixture owns `LLVMContext`, `Module`, and `MDBuilder`.
  - `getFunctionWithSingleStore()` fabricates a minimal function with one `StoreInst` to attach metadata to.
  - `checkVerifierBehaviorForOldTBAA` constructs classic scalar TBAA nodes (`createTBAARoot`, `createTBAANode`) and asserts `verifyFunction` rejects them with the expected diagnostic prefix.
  - `checkTBAAMerging` uses `createTBAAStructTagNode` and `MDNode::getMostGenericTBAA`; when the merge result is `nullptr`, `setMetadata(MD_tbaa, nullptr)` must still leave IR verifier-clean.
- Dependencies/configuration: uses metadata builders and verifier only; no pass pipeline or optimizer interaction is present here.
- Integration role: protects IR invariants around alias-analysis metadata encoding and the API behavior of “no generic merged TBAA available”.
- Risks:
  - This file is sensitive to verifier wording: the first test checks the start of the error string, so verifier diagnostic edits can break it without semantic regressions.
  - The second test depends on `setMetadata(..., nullptr)` remaining a defined metadata-clearing operation.
- Study notes: useful for understanding the migration line between unsupported legacy TBAA format and accepted struct-path TBAA, plus how null metadata results are expected to behave.
