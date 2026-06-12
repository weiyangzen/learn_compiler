# Research: sources/rustc_codegen_gcc/tests/run/ptr_cast.rs

## Purpose

This fixture checks integer casts and pointer-to-integer casts.

## Important APIs and Data Structures

Important items are `int_cast`, a tuple of cast results, `static mut ONE`, pointer casts, and `printf`.

## Control Flow

`main` destructures cast outputs, prints selected values, casts `ONE` to `*mut usize` and then to `usize`, and prints it.

## Dependencies

The fixture depends on `mini_core`, no-core/no-std support, the GCC backend, C ABI entry-point conventions, and libc declarations when it prints or exits.

## Integration Points

It integrates with the lang-test run harness, which compiles it with `mini_core` and checks the leading `// Run-time:` expectations.

## Risks

The risk is sign/zero extension, truncation, or pointer-width cast handling failure.

## Test and Build Signals

Expected stdout is `10`, `10`, `42`, and `1`.
