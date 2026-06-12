# Research: sources/rustc_codegen_gcc/tests/run/mut_ref.rs

## Purpose

This fixture checks mutable references to fields and local variables.

## Important APIs and Data Structures

Important items are `Test`, `update_num(&mut isize)`, field mutation, local mutation, and `printf`.

## Control Flow

`main` constructs a struct, updates its field by mutable reference, updates `argc`, then writes through an explicit mutable binding.

## Dependencies

The fixture depends on `mini_core`, no-core/no-std support, the GCC backend, C ABI entry-point conventions, and libc declarations when it prints or exits.

## Integration Points

It integrates with the lang-test run harness, which compiles it with `mini_core` and checks the leading `// Run-time:` expectations.

## Risks

The risk is place projection through mutable references or field offsets being wrong.

## Test and Build Signals

Expected stdout is `2`, `7`, `6`, and `11`.
