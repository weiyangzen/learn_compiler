# Research: sources/rust/library/compiler-builtins/ci/bench-walltime.sh

## Purpose
This small CI script runs wall-clock libm benchmarks with a deterministic seed.

## Important APIs/Data Structures
The only important exported value is `LIBM_SEED=benchesbenchesbenchesbencheswoo!`, which stabilizes benchmark inputs.

## Control Flow
The script exports the seed and invokes `cargo bench --package libm-test` with default features disabled and features `walltime`, `short-benchmarks`, and `build-musl`.

## Dependencies
It depends on `/bin/sh`, Cargo, the `libm-test` package, and musl build support for the benchmark configuration.

## Integration Points
This complements instruction-count benchmarks by measuring elapsed runtime for libm behavior, using the same workspace package set as the compiler-builtins CI.

## Risks
Wall-time measurements are inherently noisy and target/machine dependent. The fixed seed helps reproducibility but does not remove scheduler or hardware variance.

## Test/Build Signals
The signal is Cargo benchmark success/failure plus benchmark output. No artifact management or regression policy is handled in this script.
