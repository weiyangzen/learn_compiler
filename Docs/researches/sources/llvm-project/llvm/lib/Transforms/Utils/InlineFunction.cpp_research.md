# Research: sources/llvm-project/llvm/lib/Transforms/Utils/InlineFunction.cpp

Source group: `group-006690-9156fb01c5c2`
Grouped report: `Docs/researches/groups/group-006690-9156fb01c5c2_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/InlineFunction.cpp`
Purpose: core LLVM IR inliner implementation. It checks callsite legality, clones callee IR into caller IR, rewrites control flow/returns/EH, and preserves or reconstitutes metadata, profiling, aliasing, debug, and attribute semantics around the inline boundary.

Important symbols/configuration:
- `CanInlineCallSite`, `InlineFunctionImpl`, `InlineFunction`: public entry flow for validation then transformation.
- Hidden CLI knobs: `EnableNoAliasConversion`, `UseNoAliasIntrinsic`, `PreserveAlignmentAssumptions`, `InlinerAttributeWindow`.
- EH helpers: `LandingPadInliningInfo`, `getUnwindDestToken*`, `HandleInlinedLandingPad`, `HandleInlinedEHPad`.
- Metadata/attribute propagation: `propagateMemProfMetadata`, `propagateAllocTokenMetadata`, `PropagateCallSiteMetadata`, `PropagateInlinedFromMetadata`, `AddAliasScopeMetadata`, `AddParamAndFnBasicAttributes`, `AddReturnAttributes`.
- CFG/debug/profile maintenance: `fixupLineNumbers`, `updateCallerBFI`, `updateCallProfile`, `updateProfileCallee`, contextual-profile-aware `InlineFunction(..., PGOContextualProfile&, ...)`.

Dependencies:
- Heavy use of LLVM IR, EH, debug-info, profiling, alias-analysis, capture-tracking, callgraph/cloning/value-mapping, assumption-cache, block-frequency, ObjC ARC, memprof, assignment-tracking, and operand-bundle utilities.
- Relies on `CloneAndPruneFunctionInto`, `SSA`-safe rewrites, `IRBuilder`, and many metadata helpers.

Integration role:
- This is the semantic glue between the inliner decision layer and IR mutation layer.
- It is responsible for making inlining preserve correctness across ABI-sensitive features: personality functions, funclets, `musttail`, `deoptimize`, varargs forwarding, scoped alias metadata, `byval`, `alloc_token`, KCFI-like operand bundles, and contextual profile IDs.

Risks:
- EH handling is the highest-risk area: funclet unwind-token discovery, rewriting call-to-invoke, and nested catch/cleanup legality are subtle and verifier-sensitive.
- Metadata propagation is correctness-critical but easy to regress: memprof stack matching, alias-scope cloning, inline history, debug `inlined-at`, assignment IDs.
- Attribute propagation is intentionally conservative in places; changing it can silently introduce UB/poison or miscompile via over-strong assumptions.
- Tail-call/deopt/lifetime/stackrestore interactions are fragile because they depend on exact placement relative to returns.

Study notes:
- Read in phases: legality checks, cloning/VMap setup, post-clone metadata/attribute repair, EH rewriting, CFG merge.
- Track `FirstNewBlock`, `Returns`, `VMap`, and `ClonedCodeInfo`; they are the state carriers across almost every repair step.
- The file mixes semantic preservation with optimization preservation; separate those mentally when reviewing changes.
- The contextual profiling overload is not just bookkeeping: it remaps imported counter/callsite indices into the caller’s namespace.
