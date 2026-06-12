# Research: sources/rust/library/stdarch/crates/assert-instr-macro/build.rs

## Purpose
This build script emits a custom `optimized` cfg when the macro crate is built in release mode or with optimization level at least 2.

## Important APIs/Data Structures
- Environment reads: `OPT_LEVEL` and `PROFILE`.
- Cargo instruction: `println!("cargo:rustc-cfg=optimized")`.

## Control Flow
The script reads `OPT_LEVEL`, parses it as a number with fallback `0`, reads `PROFILE`, and emits `optimized` if `PROFILE == "release"` or `OPT_LEVEL >= 2`.

## Dependencies
It depends only on `std::env` and Cargo's build-script environment variables. The emitted cfg is accepted by the manifest lint configuration.

## Integration Points
`assert-instr-macro/src/lib.rs` checks `cfg!(optimized)` to decide whether to emit instruction assertion test shims. This build script therefore controls whether the macro is active in optimized test builds.

## Risks
Cargo profile naming or optimization-level semantics changing could affect when assertions are generated. If optimized assertions are expected in a custom profile with lower opt level, this script will suppress them.

## Test/Build Signals
Release-profile downstream tests should include generated assert-instruction tests; dev-profile tests should not. Build logs can show `cargo:rustc-cfg=optimized` when active.
