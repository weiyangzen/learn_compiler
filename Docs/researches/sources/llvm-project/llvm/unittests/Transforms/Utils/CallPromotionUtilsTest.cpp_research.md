# Research: sources/llvm-project/llvm/unittests/Transforms/Utils/CallPromotionUtilsTest.cpp

Source group: `group-007269-148a05bbbe6b`
Grouped report: `Docs/researches/groups/group-007269-148a05bbbe6b_research.md`

## `sources/llvm-project/llvm/unittests/Transforms/Utils/CallPromotionUtilsTest.cpp`

- Purpose: validates indirect-call promotion utilities, covering vtable-based direct-call promotion, legality checks, vtable comparison expansion, and context-profile updates after promotion.
- Important symbols:
  - `tryPromoteCall`: main simplification target for devirtualization-like cases.
  - `getVTableAddressPointOffset`: helper computing an address-point constant into a vtable global.
  - `promoteCallWithVTableCmp`: rewrites an indirect call into guarded direct call(s) using vtable compares.
  - `promoteCallWithIfThenElse`: promotion path integrated with context profile (`CtxProfAnalysis`).
- Dependencies/configuration: uses `CallPromotionUtils`, `CtxProfAnalysis`, IR building helpers, metadata builders, `PGOCtxProfReader/Writer`, temporary profile file helpers, and profile YAML parsing.
- Integration role:
  - tests common virtual-call patterns from IR and member-function-pointer lowering;
  - verifies promotion refuses malformed/non-legal cases: missing FP load chain, missing vtable init, external/empty vtable, null FP, signature mismatch;
  - verifies profile-aware promotion rewrites context profile counters/callsites coherently.
- Risks:
  - many fixtures depend on exact IR shapes for vtable loads and address points, so optimizer or frontend lowering changes can invalidate promotion pattern matching;
  - profile test is string-compared against YAML output, making it sensitive to serialization ordering and counter aggregation policy.
- Study notes: `TryPromoteCall` and `TryPromoteCall_MemberFunctionCalls` show the positive matching shape; `TryPromoteCall_Legality` shows that discovering a callee is insufficient without ABI-compatible signature; `PromoteWithIcmpAndCtxProf` is the key cross-cutting test for transformation plus profile maintenance.
