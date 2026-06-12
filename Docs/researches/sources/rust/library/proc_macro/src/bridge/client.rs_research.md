# Research: sources/rust/library/proc_macro/src/bridge/client.rs

## Purpose
Implements client-side proc_macro bridge types, RPC method stubs, bridge thread-local state, panic handling, and proc-macro registration descriptors.

## Important APIs/Data Structures
Defines `HandleCounters`, client `TokenStream` and `Span` wrappers, re-exported `Methods` and `Symbol`, macro `define_client_side!`, internal `Bridge`, thread-local `state`, `is_available`, `Client<I, O>`, `run_client`, and enum `ProcMacro` with constructors `custom_derive`, `attr`, and `bang`.

## Control Flow
Client method calls enter `Bridge::with`, encode an API tag and arguments into a cached `Buffer`, call the server dispatch closure, decode `Result<_, PanicMessage>`, and resume unwinding on errors. `run_client` installs panic handling, invalidates symbols, decodes globals/input, enters bridge state for the macro callback, encodes success or panic output, then invalidates symbols again. `Client::expand1/expand2` reify Rust closures to extern-C bridge entry points.

## Dependencies
Depends on bridge modules (`rpc`, `buffer`, `closure`, `handle`, `symbol`, `selfless_reify`), thread-local state, `RefCell`, atomics for handle IDs, panic hooks/catch-unwind, and crate public `TokenStream` wrappers.

## Integration Points
This is the proc_macro crate side loaded by macro crates. It talks to compiler-side `server.rs` implementations and exposes registration metadata consumed by the proc-macro harness.

## Risks
Thread-local bridge state is intentionally non-reentrant and non-Send/Sync. Symbol invalidation timing is critical. Panic hooks must hide expansion panics without losing abort diagnostics. Handle ownership for token streams must avoid double drops or use-after-free across RPC calls.

## Test/Build Signals
Signals come from procedural macro expansion tests: API use outside expansion should panic, nested expansion may switch execution strategy, and panics should propagate as `PanicMessage` rather than crossing `extern "C"` unwinds unsafely.
