# Research: sources/rust/compiler/rustc_thread_pool/src/private.rs

## Purpose
Provides sealing machinery for traits that are public for type-system reasons but should not be implementable outside the crate.

## Important APIs/Data Structures
`PrivateMarker` is public but not publicly reachable through normal API paths. The `private_decl!` macro adds a hidden `__rayon_private__` method returning `PrivateMarker`. The `private_impl!` macro implements that method for internal types.

## Control Flow
There is no runtime control flow beyond returning `PrivateMarker`. The macros expand inside trait declarations and implementations to enforce crate-private implementability.

## Dependencies
Depends only on macro expansion and `crate::private::PrivateMarker`. It is used by internal public-in-private traits such as `ThreadSpawn`.

## Integration Points
Included via `#[macro_use] mod private;` in `lib.rs`, making the macros available to sibling modules. It supports API evolution by preventing downstream implementations of sealed traits.

## Risks
Changing marker reachability or macro names can accidentally unseal traits or break internal implementations. Because macros are crate-wide, name collisions or removal would affect registry spawning abstractions.

## Test/Build Signals
Build success of modules using `private_decl!` and `private_impl!` is the primary signal. Public API compatibility tests would catch accidental exposure or implementability changes.
