# Research: sources/llvm-project/llvm/lib/Transforms/Utils/LibCallsShrinkWrap.cpp

Source group: `group-006690-9156fb01c5c2`
Grouped report: `Docs/researches/groups/group-006690-9156fb01c5c2_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/LibCallsShrinkWrap.cpp`
Purpose: shrink-wraps side-effect-light libcalls whose results are unused but may set `errno`, guarding them with synthesized error-condition branches so the call executes only on exceptional inputs.

Important symbols/configuration:
- Main worker: `LibCallsShrinkWrap` `InstVisitor`.
- Candidate discovery: `checkCandidate`.
- Transformation entry: `perform(CallInst*)`, `shrinkWrapCI`.
- Condition builders: `createCond`, `createOrCond`, `generateOneRangeCond`, `generateTwoRangeCond`, `generateCondForPow`.
- Error-class handlers: `performCallDomainErrorOnly`, `performCallRangeErrorOnly`, `performCallErrors`.
- Stats: `NumWrappedOneCond`, `NumWrappedTwoCond`.

Dependencies:
- `TargetLibraryInfo` for libfunc classification, `DomTreeUpdater`, `IRBuilder`, CFG split utilities, `MDBuilder` for unlikely branch weights, and constant folding for FP constant casting.

Integration role:
- Late scalar optimization that turns partially dead libcalls into cold-path calls.
- Especially useful after inlining/C++ abstraction cleanup, where unused math calls remain only for errno side effects.

Risks:
- Correctness depends on the conservativeness of modeled errno conditions; thresholds are hardcoded and intentionally incomplete.
- Only handles direct known library calls with unused results and FP-ish argument types.
- `pow` support is limited and conservative; unsupported shapes bail out rather than guess.
- Strict FP mode is partially respected by constrained compare creation, so FP semantics changes here need careful review.

Study notes:
- This is a profitability transform wrapped around semantic preservation of errno behavior, not ordinary DCE.
- The CFG edit pattern is straightforward: `SplitBlockAndInsertIfThen`, move original call into the cold block, mark branch unlikely.
- Good file to study LLVM’s libcall modeling boundary: many mathematically possible cases are intentionally skipped unless conditions are easy and safe to synthesize.
