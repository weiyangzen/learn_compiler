# Research: sources/rust/library/portable-simd/rust-toolchain.toml

## Purpose
Pins the portable-simd development toolchain and required components.

## Important APIs/Data Structures
Specifies nightly channel `nightly-2026-04-28` and components `rustfmt`, `clippy`, `miri`, and `rust-src`.

## Control Flow
Rustup reads this file when commands are run in the portable-simd tree and selects the pinned nightly toolchain with the requested components.

## Dependencies
Depends on rustup availability and the named nightly/components being installable.

## Integration Points
Ensures tests and formatting use a compiler new enough for `portable_simd`, `f16`, Miri, and internal feature gates used by the crate.

## Risks
Pinned nightlies age and may disappear from local installations, requiring download. Updating the toolchain can expose new feature gate, intrinsic, clippy, or Miri behavior changes.

## Test/Build Signals
A normal `cargo test`, `cargo miri test`, `cargo clippy`, or formatting run in this tree should use this pinned toolchain. Toolchain installation failures are setup signals rather than code failures.
