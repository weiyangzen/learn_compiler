# Research: sources/rustc_codegen_gcc/tests/run/static.rs

## Purpose

This fixture checks mutable statics, structs in statics, and statics containing references.

## Important APIs and Data Structures

Important items are `CONSTANT`, `TEST`, `TEST2`, `WITH_REF`, `WithRef`, and field/reference mutation.

## Control Flow

`main` prints static fields, mutates `TEST2.field`, reads through `WITH_REF`, changes the reference, and prints again.

## Dependencies

The fixture depends on `mini_core`, no-core/no-std support, the GCC backend, C ABI entry-point conventions, and libc declarations when it prints or exits.

## Integration Points

It integrates with the lang-test run harness, which compiles it with `mini_core` and checks the leading `// Run-time:` expectations.

## Risks

The risk is static initialization, relocation, mutable static stores, or reference-to-static lowering failure.

## Test and Build Signals

Expected stdout is `10`, `14`, `1`, `12`, `12`, and `1`.
