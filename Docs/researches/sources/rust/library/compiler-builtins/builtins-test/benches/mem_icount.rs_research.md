# Research: sources/rust/library/compiler-builtins/builtins-test/benches/mem_icount.rs

## Purpose

This benchmark uses gungraun/Callgrind to collect stable instruction-count metrics for compiler-builtins memory routines. It is designed to be CI-suitable compared with noisy wall-time memory benchmarks.

## Important APIs/Data Structures

The file imports `compiler_builtins::mem::{memcmp, memcpy, memmove, memset}` and gungraun macros `library_benchmark`, `library_benchmark_group`, and `main`. `Page` is 4 KiB aligned; `AlignedSlice` wraps boxed pages with a byte length and offset to create aligned or intentionally misaligned slices. Constants define page size, max alignment, and 1 MiB.

## Control Flow

Four modules define benchmark groups. `mcpy`, `mset`, and `mcmp` build aligned, same-offset, and misaligned cases over multiple lengths. `mmove` defines forward and backward overlapping moves with aligned, small, medium, and large spreads, with and without offset. Each setup function initializes buffers and prints configuration, then the benchmark calls the unsafe memory routine through `black_box`.

## Dependencies

Dependencies include gungraun, Valgrind/Callgrind at runtime, compiler-builtins memory routines, boxed slices, and standard slice/pointer operations. The Cargo bench target requires the `icount` feature.

## Integration Points

This file is the `mem_icount` bench in `builtins-test/Cargo.toml` and is run by CI benchmark scripts. Its output becomes part of benchmark baselines uploaded by the main workflow.

## Risks

Instruction counts depend on target CPU modeling, compiler codegen, and benchmark setup stability. The unsafe deref implementations must keep offsets within allocated pages. `memmove` spread calculations assert overlap assumptions; changing lengths or `MAX_ALIGN` can invalidate those cases.

## Test/Build Signals

Successful gungraun execution signals that all configured memory routines run under Callgrind without crashes and produce instruction-count data. CI baseline artifacts are the main integration signal for regression tracking.
