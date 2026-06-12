# Research: sources/rust/src/tools/opt-dist/src/training.rs

## Purpose
This module runs rustc-perf workloads to generate PGO and BOLT profiles for rustc and LLVM, merges raw profile data, logs profile statistics, and cleans temporary profile files.

## Important APIs/Data Structures
`llvm_benchmarks` and `rustc_benchmarks` build `CmdBuilder` invocations for rustc-perf collector. Profile wrapper structs are `LlvmPGOProfile`, `RustcPGOProfile`, and `BoltProfile`. `LlvmProfdata` selects host or target `llvm-profdata`. Public gatherers are `gather_llvm_profiles`, `gather_rustc_profiles`, and `gather_bolt_profiles`.

## Control Flow
Benchmark command construction sets `RUSTC`, `RUSTC_BOOTSTRAP`, selected rustc-perf profiles/scenarios/crates, and optional cargo configs. PGO gatherers run benchmarks, merge `.profraw` files with `llvm-profdata merge`, log merged/raw sizes and file counts, delete raw profile directories, and return merged profile paths. BOLT gathering runs benchmarks, glob-collects generated fdata files, merges them with `merge-fdata`, logs stats, then removes raw BOLT files.

## Dependencies
It depends on `build_helper::{LLVM_PGO_CRATES, RUSTC_PGO_CRATES}`, `Environment`, `exec::{CmdBuilder, cmd}`, `utils::io::{count_files, delete_directory}`, `glob`, `humansize`, and external tools `llvm-profdata` and `merge-fdata`.

## Integration Points
`main.rs` calls this module during Rustc PGO, LLVM PGO, and BOLT stages. It assumes rustc-perf has already been copied and built in the environment.

## Risks
Profile merging depends on the correct `llvm-profdata` origin; choosing host vs target incorrectly can fail or corrupt compatibility. Glob patterns for BOLT profiles may match unexpected files sharing the prefix. Raw profile deletion is destructive once merge succeeds.

## Test/Build Signals
Runtime signals include `Running benchmarks`, profile size logs, profile file counts, successful merged `.profdata` files in `artifact_dir`, and absence of raw profile directories/files after cleanup.
