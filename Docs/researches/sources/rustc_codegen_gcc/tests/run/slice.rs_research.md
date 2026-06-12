# Research: sources/rustc_codegen_gcc/tests/run/slice.rs

## Purpose

This fixture checks slice fat pointers and indexing.

## Important APIs and Data Structures

Important items are `index_slice(&[u32])`, `static mut TWO`, array-to-slice coercion, and `printf`.

## Control Flow

`main` creates an array and prints `index_slice(&array)`, which reads element 2.

## Dependencies

The fixture depends on `mini_core`, no-core/no-std support, the GCC backend, C ABI entry-point conventions, and libc declarations when it prints or exits.

## Integration Points

It integrates with the lang-test run harness, which compiles it with `mini_core` and checks the leading `// Run-time:` expectations.

## Risks

The risk is slice data/length representation or index GEP calculation failure.

## Test and Build Signals

Expected stdout is `5`, with status 0.
