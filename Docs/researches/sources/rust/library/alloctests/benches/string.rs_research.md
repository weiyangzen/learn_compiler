# Research: sources/rust/library/alloctests/benches/string.rs

## Purpose
Benchmarks owned `String` construction, growth, UTF-8 lossy conversion, shrinking, cloning from string slices, and insertion. It isolates allocation and UTF-8 boundary costs for common string-building workloads.

## Important APIs/Data Structures
Important APIs are `String::with_capacity`, `push_str`, `push`, `String::from_utf8_lossy`, `shrink_to_fit`, `String::from`, `str::to_string`, `insert`, and `insert_str`. `repeat` builds fixture strings, while `Bencher` and `black_box` guard measured work.

## Control Flow
Benchmarks pre-create small or long input strings where possible, then repeatedly construct, mutate, shrink, or insert into owned strings. Insertion benchmarks rebuild a fresh string each iteration so the cost includes movement of existing bytes at a controlled position.

## Dependencies
Depends on `std::iter::repeat` and the unstable `test` crate. The measured implementation is the standard `alloc::string::String` and UTF-8 conversion machinery.

## Integration Points
Runs in the allocation benchmark suite beside `str`, `slice`, and `vec` benches. It provides performance coverage for string APIs that are tested semantically elsewhere in `alloctests`.

## Risks
Insertion costs are sensitive to string length and byte offset, so fixture drift can hide regressions. Lossy UTF-8 benchmarks must continue to include ASCII, multibyte, and invalid sequences. Capacity reuse inside a loop can accidentally measure a different allocation path.

## Test/Build Signals
Signals are libtest benchmark timings for allocation, copying, UTF-8 scanning, and insertion. Requires nightly benchmark support. Build failures would generally follow API changes in `String` or the `test` crate.
