# Research: sources/rust/tests/ui/sanitizer/kcfi-c-variadic.rs
## Purpose
This listed file exercises kernel CFI sanitizer behavior for `kcfi-c-variadic`. In compiletest terms, it is expected to compile and run successfully.

## Important APIs/Data Structures
- trait `Trait`
- impl block
- fn `main`
- Attributes present: `#![feature(c_variadic)]`.

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.
- Extern declarations or FFI attributes are parsed/type-checked as part of the compile-time path.

## Dependencies
- No explicit imports or extern crates are visible; dependencies are primarily the language prelude, compiletest harness, and rustc diagnostics.

## Integration Points
- Compiler flags or environment directives are part of the contract: `compile-flags: -Zsanitizer=kcfi -Cpanic=abort -Cunsafe-allow-abi-mismatch=sanitizer`.
- Target filters and needs directives constrain where the harness should run this test.

## Risks
- Sanitizer tests depend on target support, LLVM flags, LTO mode, and runtime availability.

## Test/Build Signals
- Compiletest directives observed: `needs-sanitizer-kcfi`, `no-prefer-dynamic`, `compile-flags: -Zsanitizer=kcfi -Cpanic=abort -Cunsafe-allow-abi-mismatch=sanitizer`, `ignore-backends: gcc`, `run-pass`.
- Inline diagnostic expectation markers: 0.
- Crate/item attributes influencing the build: `#![feature(c_variadic)]`.
- Source size: 20 line(s), 511 byte(s), from the listed file only.
