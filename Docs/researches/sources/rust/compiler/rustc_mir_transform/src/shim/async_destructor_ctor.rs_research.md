# Research: sources/rust/compiler/rustc_mir_transform/src/shim/async_destructor_ctor.rs

## Purpose
This module builds async-drop-related shim bodies: constructors for async destructor glue, async drop glue coroutine bodies, and future-drop poll shims that adapt proxy and implementation coroutine layouts.

## Important APIs/Data Structures
Public module functions are `build_async_destructor_ctor_shim`, `build_async_drop_shim`, and `build_future_drop_poll_shim`. Helpers are `build_adrop_for_coroutine_shim` and `build_adrop_for_adrop_shim`. The module reuses `DropShimElaborator`, `new_body`, `local_decls_for_sig`, `FixProxyFutureDropVisitor`, and `MirPatch` from the parent shim module.

## Control Flow
The constructor shim instantiates the generic `async_drop_in_place` MIR for a concrete type and runs a small cleanup pass set. `build_async_drop_shim` creates a coroutine-like body whose first field holds the dropee pointer, returns early for no async-drop/error cases, and otherwise elaborates async-capable drop code into the body. `build_future_drop_poll_shim` dispatches based on whether the implementation coroutine is itself an async-drop coroutine. Normal coroutine shims adapt the first `Pin<&mut proxy>` argument, insert statements extracting nested implementation references, and patch places. Async-drop coroutine shims construct a new body that pins the implementation coroutine and calls `Future::poll`.

## Dependencies
The module depends on coroutine kinds/desugarings, language items (`ResumeTy`, `Pin`, `PinNewUnchecked`, `FuturePoll`), MIR construction APIs, type queries such as `needs_async_drop`, and pass-manager cleanup.

## Integration Points
These builders are called by `make_shim` for `AsyncDropGlue`, `AsyncDropGlueCtorShim`, and `FutureDropPollShim`. Generated bodies then enter runtime MIR optimization.

## Risks
The code assumes exact layout paths through proxy async-drop coroutine nesting. Incorrect field projection or pin/reference type construction can miscompile async drop polling. Error types and non-async-drop cases intentionally return minimal no-op/sync-drop bodies.

## Test/Build Signals
Signals include async-drop MIR/codegen tests, coroutine layout tests, poll/drop state-machine validation, and regressions around nested async drop and proxy-to-implementation projection rewriting.
