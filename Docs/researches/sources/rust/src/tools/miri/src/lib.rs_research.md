# Research: sources/rust/src/tools/miri/src/lib.rs

## Purpose

`lib.rs` is the root of the Miri crate. It configures unstable Rust features and lint policy, declares internal modules, imports rustc private crates, defines provenance-aware interpreter type aliases, re-exports the crate-wide API surface, exposes native-library support when enabled, and defines default rustc arguments Miri injects for stronger validation.

## Important APIs/Data Structures

- Type aliases bind rustc interpreter types to `machine::Provenance`: `Pointer`, `StrictPointer`, `Scalar`, `ImmTy`, `OpTy`, `FnArg`, `PlaceTy`, and `MPlaceTy`.
- Public re-exports expose allocation, borrow tracking, clocks, concurrency, diagnostics, evaluation, helpers, intrinsics, machine types, provenance GC, and shims.
- `native_lib` re-exports native-library setup helpers under feature and Unix guards.
- `MIRI_DEFAULT_ARGS` lists default rustc flags for Miri execution.

## Control Flow

There is no runtime control flow beyond module setup. The file establishes compile-time configuration, module visibility, and the prelude used by `use crate::*` throughout Miri. `MIRI_DEFAULT_ARGS` is consumed by the driver side to configure MIR availability, UB-preserving MIR, validation checks, and diagnostic behavior before interpretation starts.

## Dependencies

The root depends on many rustc internal crates (`rustc_const_eval`, `rustc_middle`, `rustc_abi`, `rustc_session`, and others) and links `rustc_driver` for object code. It declares all Miri implementation modules, including allocation, concurrency, diagnostics, evaluation, intrinsics, machine, math, operator, provenance GC, and shims.

## Integration Points

Every listed source file relies on this root through `crate::*`, the provenance-bound type aliases, and re-exported extension traits. The driver and evaluation setup use `MiriConfig`, `create_ecx`, `eval_entry`, and `MIRI_DEFAULT_ARGS`. Downstream modules extend `MiriInterpCx` through re-exported `EvalContextExt` traits.

## Risks

Because `lib.rs` centralizes unstable features and rustc-private crate imports, rustc internal API churn can break the whole crate. Re-exporting many extension traits through wildcard imports is convenient but can hide naming collisions. `MIRI_DEFAULT_ARGS` affects the semantics Miri observes; removing or changing MIR passes can alter diagnostics and UB detection.

## Test/Build Signals

The primary build signal is compiling the Miri crate against the current rustc internals. Behavioral signals come from cargo-miri and UI tests that expect preserved MIR, encoded MIR, disabled compiler-inserted checks, non-deduplicated diagnostics, and Miri's own UB diagnostics instead of earlier MIR pass errors.
