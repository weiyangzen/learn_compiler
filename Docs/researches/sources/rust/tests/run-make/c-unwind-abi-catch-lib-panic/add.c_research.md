# Research: sources/rust/tests/run-make/c-unwind-abi-catch-lib-panic/add.c

## Purpose

`sources/rust/tests/run-make/c-unwind-abi-catch-lib-panic/add.c` is a C input for a Rust compiler integration test. It supplies native code, ABI surface, or linker-visible symbols used by the adjacent run-make recipe.

## Important APIs and Data Structures

- Functions defined here include `add_small_numbers`.
- External declarations include `extern void panic_if_greater_than_10(unsigned x);`.
- Attributes or storage markers include `__declspec(dllexport)`.

## Control Flow

The adjacent recipe compiles this file with a C/C++ compiler or build script, links it with Rust artifacts, then executes or inspects the result. Runtime control flow is deliberately small so failures point to ABI, linker, sanitizer, or codegen behavior.

## Dependencies

Dependencies are the host or target C compiler, platform headers where included, the native linker, and adjacent Rust test files that import or export the matching symbols.

## Integration Points

It integrates with run-make tests through object files, static archives, cdylibs, build scripts, or Cargo build output. The symbol names and ABI signatures must line up with the Rust declarations in the same scenario.

## Risks

Risks include ABI drift, C/C++ compiler differences, target-specific symbol decoration, and undefined behavior in deliberately small mismatch tests that are meant to trigger diagnostics or sanitizer failures.

## Test and Build Signals

Signals are successful native compilation, expected link behavior, and the adjacent run-make assertions observing the intended stdout, exit status, symbol table, or sanitizer response.
