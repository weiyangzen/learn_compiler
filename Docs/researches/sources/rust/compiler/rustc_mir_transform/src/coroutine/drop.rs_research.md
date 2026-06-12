# Research: sources/rust/compiler/rustc_mir_transform/src/coroutine/drop.rs

## Purpose
This submodule contains drop and async-drop construction logic used by the coroutine state-machine transform. It expands async drops, elaborates coroutine upvar drops, and builds sync, async, and async-proxy drop shims.

## Important APIs/data structures
Important helpers include `cleanup_async_drops`, `has_expandable_async_drops`, `expand_async_drops`, `elaborate_coroutine_drops`, `insert_clean_drop`, `create_coroutine_drop_shim`, `create_coroutine_drop_shim_async`, and `create_coroutine_drop_shim_proxy_async`. It uses `FixReturnPendingVisitor`, poll-building helpers, `gather_dropline_blocks`, `FuturePoll`, `PinNewUnchecked`, `Poll` variants, and `DropShimElaborator`.

## Control flow
For async-capable coroutine kinds, `has_expandable_async_drops` detects non-cleanup drops with async futures. `expand_async_drops` identifies dropline blocks, rewrites eligible `Drop` terminators into a sequence that pins the async drop future, polls it, switches on `Poll`, yields on pending, and resumes either the mainline or dropline path. For sync cleanup or ineligible cases it clears async drop metadata. `insert_clean_drop` creates a drop of `SELF_ARG` for the unresumed state, and `elaborate_coroutine_drops` expands that into a drop ladder. Drop-shim builders clone the transformed body, remove coroutine metadata, switch on the coroutine state, map `CoroutineDrop` terminators, adjust return type and self argument shape, remove dead blocks, and optionally run abort-unwind repair.

## Dependencies
The file depends heavily on items from `coroutine.rs` through `use super::*`, MIR block construction, lang items for `Future::poll`, `Pin::new_unchecked`, `Poll`, and drop glue, the general drop elaboration machinery, simplification, abort-unwinding repair, and coroutine suspension-point cases created by the main transform.

## Integration points
The main `StateTransform` calls these helpers before and after layout/remapping. Generated drop bodies are stored in `body.coroutine` as sync drop, async drop, or async proxy shims, and later pass-manager/codegen paths process them as runtime MIR.

## Risks
Async drop expansion is control-flow heavy: pending yields must preserve context, resume, and dropline semantics. Cleanup blocks deliberately avoid async drops, so metadata cleanup must be correct. The cloned shim body must not retain coroutine metadata that would make later phases treat it as a coroutine body. Return type rewriting from `Poll<R>` to `Poll<()>` must update both locals and aggregate assignments.

## Test/build signals
Tests should cover coroutines with no async drops, with async drops in mainline and dropline paths, cleanup/unwind drops, unresumed-state upvar drops, returned/poisoned states, `future_drop_poll` proxy behavior, and `Poll::Pending`/`Ready` transitions. MIR validation should be run on generated drop shims after deref separation.
