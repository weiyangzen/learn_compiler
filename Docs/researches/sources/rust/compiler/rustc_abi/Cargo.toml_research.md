# Research: sources/rust/compiler/rustc_abi/Cargo.toml

## Purpose
This manifest defines the `rustc_abi` crate, which provides ABI, layout, calling convention, and data layout primitives used by compiler components and also by rust-analyzer in stable-toolchain contexts.

## Important APIs/Data Structures
Important manifest structures are optional dependencies guarded by the `nightly` feature, the `randomize` feature, and the `default = ["nightly", "randomize"]` feature set. Dependencies include `bitflags`, `rustc_hashes`, `rustc_index`, `tracing`, and optional `rand`/`rand_xoshiro` for layout randomization.

## Control Flow
Cargo builds a reduced stable-compatible crate when `nightly` is disabled. The default build enables `nightly` dependencies and type layout randomization support. The `randomize` feature depends on `nightly`, tying randomized layout logic to rustc-internal support crates.

## Dependencies
Internal optional dependencies include `rustc_data_structures`, `rustc_error_messages`, `rustc_errors`, `rustc_macros`, `rustc_serialize`, and `rustc_span`. `rustc_index` is included with default features disabled unless the `nightly` feature re-enables its nightly mode.

## Integration Points
This manifest is the feature boundary between compiler-internal builds and external consumers such as rust-analyzer. The source files use `#[cfg(feature = "nightly")]` heavily, so this manifest controls which APIs are present.

## Risks
Changing default features can break either rustc bootstrap expectations or stable-toolchain external users. Randomization dependencies must remain optional because stable consumers should not be forced through rustc-only crates. Dependency ordering is likely checked by tidy based on the comments.

## Test/Build Signals
Signals include building `rustc_abi` with default features, building without `nightly` for stable-toolchain consumers, and running crate tests such as the `extern_abi` tests. Feature combinations should compile cleanly because several modules are conditionally exported.
