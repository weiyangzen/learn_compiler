# Research: sources/rustc_codegen_gcc/tests/run/array.rs

## Purpose

This fixture checks array creation, indexing through mutable statics, and returning arrays from functions.

## Important APIs and Data Structures

Important items are `make_array`, local arrays, `static mut ONE`, and libc `printf`.

## Control Flow

`main` prints three elements from one array and an argc-selected element from another.

## Dependencies

The fixture depends on `mini_core`, no-core/no-std support, the GCC backend, C ABI entry-point conventions, and libc declarations when it prints or exits.

## Integration Points

It integrates with the lang-test run harness, which compiles it with `mini_core` and checks the leading `// Run-time:` expectations.

## Risks

The risk is array layout, GEP/index calculation, or return-by-value array handling failure.

## Test and Build Signals

Expected stdout is `42`, `7`, `5`, and `10`, with status 0.
