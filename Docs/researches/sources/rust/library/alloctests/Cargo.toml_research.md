# Research: sources/rust/library/alloctests/Cargo.toml

## Purpose

`Cargo.toml` defines the `alloctests` crate, Rust's allocation-library test and benchmark package. It configures explicit test and benchmark targets rather than relying on Cargo auto-discovery.

## Important APIs/Data Structures

- Package metadata names the crate `alloctests`, version `0.0.0`, edition `2024`, and Rust repository/license information.
- `[lib]` points to `lib.rs` with `test = true`, `bench = true`, and `doc = false`.
- Dev dependencies are `rand` with `alloc` feature and `rand_xorshift`.
- Explicit targets include `alloctests`, `vec_deque_alloc_error`, `allocbenches`, and `vec_deque_append_bench`.
- Unexpected cfg lint configuration whitelists `no_global_oom_handling`, `no_rc`, `no_sync`, and `randomized_layouts`.

## Control Flow

Cargo uses this manifest to compile the library test harness and selected bench harnesses. `autotests = false` and `autobenches = false` mean only listed target tables are built. The lint block keeps known custom cfg names from producing unexpected-cfg warnings.

## Dependencies

The manifest depends on the Rust workspace providing the allocation library and test infrastructure. Benchmark and randomized tests depend on `rand` and deterministic `rand_xorshift`.

## Integration Points

This file is the entry point for `library/alloctests` in Rust's build system. `benches/lib.rs` is exposed as `allocbenches`, and `tests/lib.rs` collects the main allocation tests.

## Risks

Adding files under `tests` or `benches` does not automatically include them because auto-discovery is disabled. Incorrect cfg whitelist entries can hide or introduce warnings. Dependency changes can affect bootstrap reproducibility.

## Test/Build Signals

Signals include successful `cargo test -p alloctests`-style target resolution in the Rust build, `./x test library/alloctests`, `./x bench library/alloctests`, and absence of unexpected-cfg warnings for the listed custom cfg names.
