# Research: sources/rust/src/tools/miri/src/shims/unix/android/mod.rs

## Purpose
This is the Android-specific Unix shim module root. It exposes the Android foreign-item dispatcher and Android thread helper module.

## Important APIs/Data Structures
The file declares `pub mod foreign_items;` and `pub mod thread;`. It defines no local structs, enums, traits, or functions.

## Control Flow
There is no runtime control flow. Module visibility controls whether parent Unix shim dispatch can call Android-specific foreign items and thread operations.

## Dependencies
The module depends on the two child modules compiling for Android-related targets and on the parent Unix shim tree including this module in its OS routing.

## Integration Points
`foreign_items.rs` provides Android symbol dispatch. `thread.rs` provides the `prctl` helper used by that dispatch. Other Unix shims import these through `crate::shims::unix::android`.

## Risks
Because this file only wires modules, the main risk is visibility or module path drift if Android shims are reorganized.

## Test/Build Signals
Android-target builds are the primary signal. Any missing child module or changed public API should surface as compile errors in Android foreign-item dispatch tests.
