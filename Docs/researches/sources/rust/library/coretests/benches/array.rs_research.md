# Research: sources/rust/library/coretests/benches/array.rs

## Purpose

This benchmark file measures `array::map` performance across different element sizes and array lengths.

## Important APIs and Data Structures

- Imports `test::{Bencher, black_box}`.
- Defines the `map_array!` macro to generate benchmark functions.
- Generated benchmarks include mapping `u64` to `u64`, `u64` to `[u64; 4]`, and `[u64; 4]` to `u64`.
- Array sizes are chosen as 80, 640, and 2560 elements for the listed cases.

## Control Flow

Each generated benchmark initializes an array with a repeated start item. In each iteration it sends the array through `black_box`, calls `.map` with a closure that black-boxes the mapped value, and black-boxes the overall mapped array result through the benchmark harness expression. The macro expands the same structure for all size/type combinations.

## Dependencies

The file depends on the unstable `test` crate benchmark harness and the inherent array `.map` implementation from core. It is included in the `corebenches` target configured by `coretests/Cargo.toml`.

## Integration Points

These benchmarks are performance signals for array mapping code generation, move behavior, and stack handling for large arrays. They are relevant to compiler and library changes affecting `[T; N]::map`.

## Risks

Large arrays can stress stack usage and optimizer heuristics. `black_box` controls unwanted constant folding, but small changes can alter whether the benchmark measures mapping, copying, or optimization artifacts. Changing element sizes changes the performance question being measured.

## Test and Build Signals

Benchmark build success confirms the generated functions compile for large arrays and mixed source/target element sizes. Benchmark timing trends can reveal regressions in array mapping, especially for large arrays and maps that change element size.
