# Research: sources/rust/compiler/rustc_mir_transform/src/inline.rs

## Purpose
`inline.rs` implements MIR inlining. It has a normal optimization pass gated by MIR optimization settings and a required `ForceInline` pass for functions annotated with `#[rustc_force_inline]`. The pass resolves direct callsites, checks MIR availability and codegen compatibility, decides whether the callee is a good MIR-inlining candidate, instantiates and validates the callee body, and integrates the callee blocks into the caller.

## Important APIs and Data Structures
- `Inline` and `ForceInline` implement `MirPass`.
- `CallSite` records the resolved callee `Instance`, instantiated signature, caller block, and source info.
- `Inliner` is the strategy trait shared by normal and force inlining.
- `NormalInliner` tracks history, top-down expansion count, change state, and whether the caller is an inline forwarder.
- `ForceInliner` tracks history and emits hard errors on failure.
- `inline`, `process_blocks`, `resolve_callsite`, `try_inlining`, `check_mir_is_available`, `check_codegen_attributes`, and `inline_call` are the main pipeline.
- `Integrator` is a `MutVisitor` that remaps locals, source scopes, basic blocks, unwind actions, returns, and debug scopes from callee to caller.

## Control Flow
`Inline::run_pass` or `ForceInline::run_pass` calls `inline::<Strategy>`, then runs `simplify_cfg` if anything changed. The pass only processes function or closure bodies. Each non-cleanup block is inspected for direct `FnDef` calls, normalized into an `Instance`, and rejected for recursion/history, virtual/intrinsic calls, ABI mismatches, unavailable MIR, invalid inline attributes, target-feature/sanitizer/instruction-set incompatibility, unsized arguments, validation failure, or signature mismatch.

Normal inlining applies cost thresholds using `CostChecker`, with lower thresholds for forwarders or depth-limited contexts and bonuses for tiny bodies. Force inlining requires only force-marked callees and reports `ForceInlineFailure` if a required inline fails. On success, `inline_call` splits return flow, creates temporaries for arguments and tricky destinations, remaps the cloned callee body, inserts storage markers for always-live locals, appends locals/scopes/blocks/debug info, redirects the original call block to the inlined start, and merges required constants and mentioned items.

## Dependencies
The pass depends on codegen attributes, HIR owner kind, MIR visitors, type normalization and `Instance` resolution, `CostChecker`, `simplify_cfg`, `validate_types`, `check_inline`, subtype utilities, and the `inline::cycle` module through the `mir_callgraph_cyclic` query used in availability checks.

## Integration Points
Normal inlining is enabled according to `-Zinline-mir`, MIR opt level, codegen opt level, and incremental compilation state. Force inlining is required and non-overridable. The pass coordinates with reachability/cross-crate inlining (`cross_crate_inlinable`), monomorphization (`mentioned_items`), required constants, debug-info preservation flags, and cycle detection. It assumes false unwinds have been removed before inlining.

## Risks
Inlining risks include query cycles, exponential MIR growth, unsound ABI/target-feature movement, invalid storage lifetime changes, wrong unwind remapping, incorrect handling of `RustCall` tuple spreading, and debug-scope corruption. The file mitigates these with history and depth limits, callgraph cycle checks, cost thresholds, codegen-attribute checks, type validation, temporary creation for alias-sensitive destinations, and explicit remapping logic in `Integrator`.

## Test and Build Signals
Useful signals include MIR-opt tests for successful inline rewrites, forced inline diagnostics, recursion/cycle avoidance, closures and `RustCall`, cleanup/unwind paths, destination projections, debug-info preservation, cross-crate eligibility, sanitizer/target-feature incompatibility, and tail-call rejection. Build failures often surface through MIR validation, type validation, or changed query APIs.
