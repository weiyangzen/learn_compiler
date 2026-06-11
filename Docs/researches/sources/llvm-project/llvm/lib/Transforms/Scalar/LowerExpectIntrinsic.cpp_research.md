# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/LowerExpectIntrinsic.cpp

Source group: `group-006679-68dccccb0c11`
Grouped report: `Docs/researches/groups/group-006679-68dccccb0c11_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/LowerExpectIntrinsic.cpp`
- Purpose: lowers `llvm.expect` and `llvm.expect_with_probability` intrinsics into branch weight metadata (`MD_prof`) and then removes the intrinsic calls.
- Important symbols/config: hidden flags `likely-branch-weight` and `unlikely-branch-weight` define default skew for plain `expect`. `getBranchWeight()` derives metadata weights, including probability-based scaling for `expect_with_probability`. `handleBrSelExpect()` covers conditional branches and selects; `handleSwitchExpect()` handles switches; `handlePhiDef()` back-propagates expectation info to dominating branches feeding PHIs.
- Key dependencies: IR metadata utilities (`MDBuilder`, `setBranchWeights`), `misexpect` utilities for validation/instrumentation checks, intrinsic IDs, and lightweight pattern reasoning over `icmp`, `zext`, `sext`, and `xor`.
- Integration role: function pass `LowerExpectIntrinsicPass`. It first annotates terminators/selects, then walks instructions backward to infer PHI-related probabilities before deleting the intrinsic and replacing all uses with the original value.
- Risks: only specific value-shaping operations are recognized when tracing PHI definitions; unsupported transforms simply stop propagation. Probability encoding uses large 32-bit weights and assumes valid frontend-provided FP constants in `[0,1]`. Metadata is advisory, so downstream consumers decide how much it matters.
- Study notes: the PHI backward-propagation logic is the non-obvious part; the rest is mostly mechanical conversion from intrinsic semantics to profile metadata.
