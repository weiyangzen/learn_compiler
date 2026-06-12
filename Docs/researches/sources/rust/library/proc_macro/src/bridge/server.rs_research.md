# Research: sources/rust/library/proc_macro/src/bridge/server.rs

## Purpose
Implements server-side proc_macro bridge traits, request dispatch, execution strategies, handle storage, and client invocation helpers.

## Important APIs/Data Structures
Defines `HandleStore<S>`, type aliases `MarkedTokenStream`, `MarkedSpan`, and `MarkedSymbol`, generated trait `Server`, `Dispatcher<S>`, trait `ExecutionStrategy`, `MaybeCrossThread` with constants `SAME_THREAD` and `CROSS_THREAD`, `MessagePipe<T>`, `run_server`, and `Client::run` overloads for one- and two-token-stream macro inputs.

## Control Flow
`run_server` creates a dispatcher and handle store, encodes expansion globals plus input, asks the execution strategy to run the client, then decodes the result. `Dispatcher::dispatch` decodes an API tag, decodes and unmarks arguments, invokes the server method under `catch_unwind` when possible, and encodes either result or panic. `MaybeCrossThread` either runs client/server dispatch in the same thread with a reentrance guard or spawns the client on another thread and shuttles buffers through a synchronous message pipe.

## Dependencies
Depends on the shared bridge protocol, `client::HandleCounters`, handle stores, `mpsc`, thread-local `Cell`, panic handling, and the concrete compiler-side implementation of `Server`.

## Integration Points
This is the compiler-side counterpart to `client.rs`. rustc implements `Server` to service token stream, span, literal, diagnostic, and environment/path API calls from proc macro crates.

## Risks
Same-thread reentrance is explicitly unsupported and must switch to cross-thread execution for nested macro expansion. Handle ownership and panic propagation must remain correct across thread boundaries. Dispatch tag order must match the client-generated API tags.

## Test/Build Signals
Proc_macro expansion suites exercise same-thread and cross-thread paths, token stream ownership, span interning, nested expansion behavior, and panic propagation. Deadlocks in `MessagePipe` or reentrance assertions are important failure signals.
