# Research: sources/rust/tests/ui/sanitizer/cfi/async-closures.rs
## Purpose
This listed file exercises sanitizer CFI/KCFI compile-time option and type-metadata behavior for `async-closures`. Source comments summarize the scenario as: Check various forms of dynamic closure calls. In compiletest terms, it is expected to compile and run successfully.

## Important APIs/Data Structures
- fn `identity`
- fn `main`
- Attributes present: `#![feature(async_fn_traits)]`, `#[inline(never)]`.

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.

## Dependencies
- Imports: `std::ops::AsyncFn`.

## Integration Points
- Edition selection is an integration point because the same syntax/name can change meaning across editions: `edition: 2021`.
- Compiler flags or environment directives are part of the contract: `compile-flags: -C target-feature=-crt-static -C unsafe-allow-abi-mismatch=sanitizer`, `[cfi] compile-flags: -C codegen-units=1 -C lto -C prefer-dynamic=off -C opt-level=0`, `[cfi] compile-flags: -Z sanitizer=cfi`, `[kcfi] compile-flags: -Z sanitizer=kcfi`, `[kcfi] compile-flags: -C panic=abort -Z panic-abort-tests -C prefer-dynamic=off`.
- Revision-specific annotations mean the test is run in multiple compiletest configurations with different expected diagnostics.
- Target filters and needs directives constrain where the harness should run this test.

## Risks
- Sanitizer tests depend on target support, LLVM flags, LTO mode, and runtime availability.

## Test/Build Signals
- Compiletest directives observed: `edition: 2021`, `revisions: cfi kcfi`, `only-linux`, `ignore-backends: gcc`, `[cfi] needs-sanitizer-cfi`, `[kcfi] needs-sanitizer-kcfi`, `compile-flags: -C target-feature=-crt-static -C unsafe-allow-abi-mismatch=sanitizer`, `[cfi] compile-flags: -C codegen-units=1 -C lto -C prefer-dynamic=off -C opt-level=0`, `[cfi] compile-flags: -Z sanitizer=cfi`, `[kcfi] compile-flags: -Z sanitizer=kcfi`, `[kcfi] compile-flags: -C panic=abort -Z panic-abort-tests -C prefer-dynamic=off`, `run-pass`.
- Inline diagnostic expectation markers: 0.
- Crate/item attributes influencing the build: `#![feature(async_fn_traits)]`, `#[inline(never)]`.
- Platform/configuration tokens seen in source: `linux`.
- Source size: 33 line(s), 1029 byte(s), from the listed file only.
