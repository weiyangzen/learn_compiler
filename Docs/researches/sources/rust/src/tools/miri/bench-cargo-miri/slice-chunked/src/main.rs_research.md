# Research: sources/rust/src/tools/miri/bench-cargo-miri/slice-chunked/src/main.rs

## Purpose

This benchmark adapts a grayscale-to-RGBA slice chunking pattern to stress Miri Tree Borrows and provenance garbage collection behavior.

## Important APIs and Data Structures

Important items are `const N: usize = 1000`, `input_vec() -> Vec<u8>`, `Vec::with_capacity`, `slice::chunks(2)`, repeated `Vec::push`, and the final `assert_eq!`.

## Control Flow

`main` computes `data_len = 2 * N`, reserves an output vector, builds an input vector of `N` zero bytes, iterates over `img_data.chunks(2)`, maps each two-byte gray/alpha pair to four RGBA bytes, and asserts the output length.

## Dependencies

It depends only on standard `Vec` and slice chunk iteration.

## Integration Points

The file integrates with Tree Borrows benchmarking, especially with `MIRIFLAGS="-Zmiri-tree-borrows -Zmiri-provenance-gc=100"`, and with the cargo-miri benchmark runner.

## Risks

The code assumes `N` is even because it indexes `slice[1]` for every chunk; changing `N` to an odd value would panic. Changing chunk size or output length can erase the intended borrow-tree workload.

## Test and Build Signals

Signals are successful completion and the final length assertion. Performance signals are most meaningful when run with the Tree Borrows/provenance GC flags noted in the source comment.
