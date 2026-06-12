# Research: sources/rust/compiler/rustc_proc_macro/Cargo.toml

## Purpose
This manifest defines the `rustc_proc_macro` crate as a wrapper around `library/proc_macro/src/lib.rs` for compiler bootstrap use. The comments explain that a separate crate avoids duplicate `libproc_macro.rlib` copies in the sysroot and avoids confusing bootstrap workspace member discovery.

## Important APIs/data structures
The manifest declares package metadata (`name = "rustc_proc_macro"`, version `0.0.0`, edition `2024`), a library target with `test = false` and `doctest = false`, one dependency on `rustc-literal-escaper`, and a `rustc-dep-of-std` feature.

## Control flow
Cargo resolves this crate as a normal library target, but the actual source path points outside the crate directory. Tests and doctests are disabled so bootstrap does not try to test the proc macro library through this wrapper.

## Dependencies
The crate depends on `rustc-literal-escaper = "0.0.7"`. Its source depends implicitly on the standard proc macro library source at `../../library/proc_macro/src/lib.rs`.

## Integration points
This manifest integrates the standard `proc_macro` implementation into the rustc workspace/sysroot build without using a direct path dependency that would duplicate artifacts.

## Risks
Changing the `path` or collapsing this wrapper into a direct dependency can break sysroot layout. Enabling tests or doctests could introduce bootstrap behavior that the wrapper deliberately avoids.

## Test/build signals
Successful bootstrap or workspace metadata generation is the primary signal. Cargo-level validation should confirm the target resolves to the intended library source and the `rustc-dep-of-std` feature remains available.
