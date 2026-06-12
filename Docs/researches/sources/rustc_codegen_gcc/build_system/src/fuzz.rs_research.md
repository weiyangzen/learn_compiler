# Research: sources/rustc_codegen_gcc/build_system/src/fuzz.rs

## Purpose
This file drives differential fuzzing of `rustc_codegen_gcc` against LLVM using `rustlantis`-generated Rust programs. It can fuzz a seed range or reduce an existing reproducer.

## Important APIs/Data Structures
`run()` parses `--start`, `--count`, `--jobs`, `--reduce`, and `--help`. `fuzz_range` schedules seed tests across worker threads with an atomic counter. `debug_llvm`, `release_gcc`, `generate`, `test`, `test_file`, and `test_cached` form the generation/compile/run/compare pipeline. `ResultCache` caches LLVM and original GCC output for reducer passes.

## Control Flow
Normal fuzzing clones or updates `clones/rustlantis`, builds it in release mode, then calls `fuzz_range(start, start + count, threads)`. Each worker generates a source file, compiles and runs it with LLVM, compiles and runs it with GCC through `./y.sh rustc -O`, and compares combined stdout/stderr. Compile-time failures are copied to `target/fuzz/compiletime_error`; runtime mismatches are copied to `target/fuzz/runtime_error` and then passed to `reduce::reduce` when debug-print variants still reproduce. `--reduce <path>` bypasses fuzzing and reduces the provided file.

## Dependencies
The file depends on the local `reduce` module, rustlantis, `cargo`, `rustc`, `./y.sh`, the host filesystem temp directory, and utility command runners. It also relies on executable artifacts using `.llvm_elf` and `.gcc_elf` suffixes.

## Integration Points
`main.rs` dispatches the `fuzz` command here. `reduce.rs` calls back into `test_cached` to validate transformations. The fuzz harness exercises the same configured backend wrapper used by normal build/test commands.

## Risks
The worker join handles are dropped without explicit joining after completion checks, so panics inside workers may be easy to miss. Progress ETA can divide by zero early in a run. The differential oracle assumes LLVM debug output is the reference and that stdout plus stderr comparison is stable. Generated temp file names are seed-based and can collide across concurrent invocations.

## Test/Build Signals
Passing fuzz seeds leave no artifacts. Compile failures appear under `target/fuzz/compiletime_error/fuzz<seed>.rs`, runtime mismatches under `target/fuzz/runtime_error/fuzz<seed>.rs`, and reducer stages create `.rs.<stage>` snapshots.
