# Research: sources/rust/library/coretests/benches/slice.rs

## Purpose

Benchmarks slice binary search, rotation, `swap_with_slice`, filling, and fold optimization over slices.

## Important APIs and Data Structures

Important structures and helpers are `Cache`, `Cache::size`, `binary_search`, `binary_search_worst_case`, `Rgb`, `Rgb::new`, and macros `rotate!` and `swap_with_slice!`.

## Control Flow

Binary-search benches build vectors sized to approximate cache levels and test hit/miss or worst-case layouts. Rotation and swap macros generate workloads over element types of different sizes. Additional benches call `slice.fill` for a byte-sized newtype and fold a slice to the last `NonNull` reference.

## Dependencies

Depends on `core::ptr::NonNull`, `test::{Bencher, black_box}`, `Vec`, slice methods `binary_search`, `rotate_right`, `swap_with_slice`, `fill`, and iterator `fold`.

## Integration Points

Loaded by `benches/lib.rs`; it exercises core slice algorithms and optimization-sensitive iterator lowering over slices.

## Risks

Cache-size labels are approximations and machine-dependent. Rotation and swap workloads mutate persistent vectors across iterations, so state changes are part of the workload.

## Test and Build Signals

Build signal is successful macro expansion of all generated slice benches. Runtime signal is benchmark timing across cache sizes, element widths, duplicate data, and worst-case search.
