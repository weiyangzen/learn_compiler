# Research: sources/rust/compiler/rustc_target/src/spec/base/linux_musl.rs

## Purpose
Defines musl Linux target options.

## Important APIs/Data Structures
Exposes `opts() -> TargetOptions`, setting `env: Musl`, musl self-contained CRT pre/post objects, and `LinkSelfContainedDefault::InferredForMusl` over Linux defaults.

## Control Flow
Returns a struct update literal layered on `base::linux::opts()`.

## Dependencies
Uses Linux base options, CRT object helpers, and link self-contained defaults.

## Integration Points
Concrete musl targets inherit this to support Rust-distributed CRT objects and musl static/self-contained workflows.

## Risks
CRT object order and self-contained inference are link-critical. Changes can break static binaries or require external musl toolchains unexpectedly.

## Test/Build Signals
musl static and dynamic link tests, self-contained CRT fallback tests, and startup smoke tests are relevant.
