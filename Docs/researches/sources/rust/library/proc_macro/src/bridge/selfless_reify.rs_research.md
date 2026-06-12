# Research: sources/rust/library/proc_macro/src/bridge/selfless_reify.rs

## Purpose
Reifies zero-sized/selfless Rust closures into `extern "C"` function pointers for proc_macro client entry points.

## Important APIs/Data Structures
Provides helper machinery used by `Client::expand1` and `Client::expand2`, including a const-compatible path that turns a copyable closure with no captured runtime state into an ABI-stable bridge function pointer.

## Control Flow
The reification layer stores the closure type at compile time and exposes an extern-C trampoline that reconstructs/calls the closure for each `BridgeConfig` invocation. It avoids passing Rust closure objects across the ABI boundary.

## Dependencies
Depends on `BridgeConfig`, `Buffer`, function pointer ABI rules, and assumptions that registered proc macro expansion closures are copyable and selfless enough for this reification approach.

## Integration Points
Called from `client.rs` when constructing `Client<_, _>` values for custom derive, attribute, and bang proc macros.

## Risks
Soundness depends on only reifying closures that do not require runtime environment storage incompatible with a plain function pointer. ABI or const-evaluation changes can affect this pattern.

## Test/Build Signals
Successful registration and invocation of proc macros through `ProcMacro::custom_derive`, `attr`, and `bang` exercise this layer. Failures would appear as incorrect expansion callbacks or ABI crashes.
