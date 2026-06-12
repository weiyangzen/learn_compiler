# Research: sources/rust/library/proc_macro/src/bridge/closure.rs

## Purpose
Provides a C-compatible wrapper for `&mut dyn FnMut(Buffer) -> Buffer` used as the bridge dispatch callback.

## Important APIs/Data Structures
Defines `#[repr(C)] struct Closure<'a>` with a function pointer, raw environment pointer, and phantom marker preventing Send/Sync. Implements `From<&mut F>` for closures and method `call`.

## Control Flow
Converting from a mutable closure stores a typed trampoline function and erased environment pointer. Calling `Closure::call` invokes the trampoline, casts the environment back to `F`, and passes the `Buffer` through.

## Dependencies
Depends on raw pointer casts, `PhantomData`, and the bridge `Buffer` type.

## Integration Points
Used in `BridgeConfig` and by client/server execution paths to let one side synchronously call the other's dispatcher without exposing Rust trait object ABI.

## Risks
The erased environment pointer must not outlive the original mutable closure. The repr(C) layout avoids trait object ABI issues but shifts safety to lifetime discipline and non-Send/Sync marker correctness.

## Test/Build Signals
Indirectly tested whenever proc_macro RPC dispatch succeeds in same-thread or cross-thread execution. Lifetime misuse would likely show as crashes during macro expansion.
