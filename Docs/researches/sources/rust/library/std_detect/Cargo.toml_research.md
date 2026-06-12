# Research: sources/rust/library/std_detect/Cargo.toml

## Purpose
This manifest defines the `std_detect` crate, Rust's standard-library runtime CPU feature detection component.

## Important APIs/Data Structures
- Package metadata names the crate `std_detect`, version `0.1.5`, edition `2024`, and describes it as standard runtime CPU feature detection.
- Dependencies use workspace std crates: `rustc-std-workspace-core` as `core` and `rustc-std-workspace-alloc` as `alloc`.
- Non-Windows targets depend on `libc` without default features.
- Feature `std_detect_env_override` enables environment-based feature disabling in `cache.rs`.

## Control Flow
Cargo uses this file to select dependencies and crate features. The conditional libc dependency means Windows builds avoid libc while Unix-like OS backends can call platform APIs.

## Dependencies
The manifest depends on the Rust standard-library workspace crates and optionally libc for non-Windows targets. It has maintenance badges pointing at the `rust-lang/stdarch` repository.

## Integration Points
This is the build entry point for all `std_detect/src/detect` modules. Feature flags here affect whether the runtime cache honors `RUST_STD_DETECT_UNSTABLE` overrides.

## Risks
Dependency or feature changes affect all architecture detection macros. Removing libc for a target that needs OS probing would break auxvec/sysctl/syscall backends.

## Test/Build Signals
Successful package resolution confirms workspace std crates and target-specific libc dependencies are available. Enabling `std_detect_env_override` should compile the alternate cache initialization path.
