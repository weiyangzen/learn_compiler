# Research: sources/rust/library/compiler-builtins/builtins-test/Cargo.toml

## Purpose

This manifest defines the `builtins-test` crate, which hosts correctness tests and benchmarks for the compiler-builtins implementations.

## Important APIs/Data Structures

The crate depends on `compiler_builtins` with `unstable-public-internals`, deterministic `rand_xoshiro`, and `rustc_apfloat`. Optional dependencies `criterion` and `gungraun` back wall-time and instruction-count benchmarks. Features include default architecture support, `c`, `icount`, `walltime`, and `benchmarking-reports`.

## Control Flow

Cargo uses feature gates to decide which benchmark binaries are available. Most float benchmark targets require `walltime`; `mem_icount` requires `icount`. The default feature mirrors compiler-builtins default architecture support because the dependency disables default features explicitly.

## Dependencies

Dependencies include the workspace shim `compiler_builtins`, `paste` for macro support in dev/tests, `criterion` for wall-time benchmarks, `gungraun` for Callgrind instruction counts, and `rustc_apfloat` for floating-point reference behavior.

## Integration Points

The manifest wires benchmark source files under `benches/` into Cargo. It integrates with CI benchmark jobs, the shared benchmark helper module, and compiler-builtins internals that are intentionally exposed for testing.

## Risks

Feature mismatch between this manifest and compiler-builtins can benchmark or test the wrong implementation set. Optional benchmark dependencies can hide compile failures until the corresponding feature is enabled. Enabling `c` changes which compiler-rt implementations are included.

## Test/Build Signals

Signals include successful `cargo test -p builtins-test`, feature builds for `walltime` and `icount`, and benchmark execution through CI scripts. Bench target compile failures usually identify macro, cfg, or symbol availability drift.
