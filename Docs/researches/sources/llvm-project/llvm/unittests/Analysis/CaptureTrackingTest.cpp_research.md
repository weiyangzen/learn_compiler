# Research: sources/llvm-project/llvm/unittests/Analysis/CaptureTrackingTest.cpp

Source group: `group-007226-df25b03a6d9c`
Grouped report: `Docs/researches/groups/group-007226-df25b03a6d9c_research.md`

## `sources/llvm-project/llvm/unittests/Analysis/CaptureTrackingTest.cpp`
Purpose: validates pointer capture analysis limits and per-use reporting behavior.

- Important symbols: `PointerMayBeCaptured`, `PointerMayBeCapturedBefore`, custom `CollectingCaptureTracker` overriding `captured` and `tooManyUses`.
- Dependencies: parsed IR via `parseAssemblyString`, `DominatorTree`, `ReturnInst`, `cmpxchg`, operand bundles, and nocapture call attributes.
- Integration role: confirms `MaxUsesToExplore` cutoff behavior for both whole-function and before-instruction capture queries, and ensures repeated uses within one instruction are each surfaced as distinct `Use` records.
- Risks: expectations depend on exact operand numbering, including operand bundle positions and `cmpxchg` operand ordering; internal IR operand layout changes would break tests.
- Study notes: `MultipleUsesInSameInstruction` is the key behavioral spec: capture tracking is use-granular, not instruction-granular.
