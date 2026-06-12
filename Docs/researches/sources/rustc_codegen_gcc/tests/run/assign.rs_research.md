# Research: sources/rustc_codegen_gcc/tests/run/assign.rs

## Purpose

This fixture checks assignment, mutable arguments, mutable references, and reassignment.

## Important APIs and Data Structures

Important items are `inc`, `inc_ref`, mutable `argc`, dereference assignment, and `printf`.

## Control Flow

`main` increments argc by value, updates it through a mutable reference, then assigns a new literal.

## Dependencies

The fixture depends on `mini_core`, no-core/no-std support, the GCC backend, C ABI entry-point conventions, and libc declarations when it prints or exits.

## Integration Points

It integrates with the lang-test run harness, which compiles it with `mini_core` and checks the leading `// Run-time:` expectations.

## Risks

The risk is place assignment or mutable-reference store/load ordering issues.

## Test and Build Signals

Expected stdout is `2`, `7 8`, and `10`.
