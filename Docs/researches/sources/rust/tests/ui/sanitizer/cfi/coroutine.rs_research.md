# Research: sources/rust/tests/ui/sanitizer/cfi/coroutine.rs
## Purpose
This listed file exercises sanitizer CFI/KCFI compile-time option and type-metadata behavior for `coroutine`. Source comments summarize the scenario as: Verifies that we can call dynamic coroutines. In compiletest terms, it is expected to compile and run successfully.

## Important APIs/Data Structures
- fn `general_coroutine`
- fn `async_fn`
- fn `async_coroutine`
- fn `async_gen_coroutine`
- fn `gen_coroutine`
- Attributes present: `#![feature(coroutines, stmt_expr_attributes)]`, `#![feature(coroutine_trait)]`, `#![feature(gen_blocks)]`, `#![feature(async_iterator)]`, `#[test]`.

## Control Flow
- Async syntax or future construction is present, so edition parsing and lowered async forms participate in the test.

## Dependencies
- Imports: `std::ops::{Coroutine, CoroutineState}`, `std::pin::{pin, Pin}`, `std::task::{Context, Poll, Waker}`, `std::async_iter::AsyncIterator`.

## Integration Points
- Edition selection is an integration point because the same syntax/name can change meaning across editions: `edition: 2024`.
- Compiler flags or environment directives are part of the contract: `compile-flags: -C target-feature=-crt-static`, `compile-flags: -C unsafe-allow-abi-mismatch=sanitizer`, `[cfi] compile-flags: -C codegen-units=1 -C lto -C prefer-dynamic=off -C opt-level=0`, `[cfi] compile-flags: -Z sanitizer=cfi`, `[kcfi] compile-flags: -Z sanitizer=kcfi`, `[kcfi] compile-flags: -C panic=abort -Z panic-abort-tests -C prefer-dynamic=off`, `compile-flags: --test`.
- Revision-specific annotations mean the test is run in multiple compiletest configurations with different expected diagnostics.
- Target filters and needs directives constrain where the harness should run this test.

## Risks
- Sanitizer tests depend on target support, LLVM flags, LTO mode, and runtime availability.

## Test/Build Signals
- Compiletest directives observed: `revisions: cfi kcfi`, `only-linux`, `ignore-backends: gcc`, `edition: 2024`, `[cfi] needs-sanitizer-cfi`, `[kcfi] needs-sanitizer-kcfi`, `compile-flags: -C target-feature=-crt-static`, `compile-flags: -C unsafe-allow-abi-mismatch=sanitizer`, `[cfi] compile-flags: -C codegen-units=1 -C lto -C prefer-dynamic=off -C opt-level=0`, `[cfi] compile-flags: -Z sanitizer=cfi`, `[kcfi] compile-flags: -Z sanitizer=kcfi`, `[kcfi] compile-flags: -C panic=abort -Z panic-abort-tests -C prefer-dynamic=off`, plus 2 more.
- Inline diagnostic expectation markers: 0.
- Crate/item attributes influencing the build: `#![feature(coroutines, stmt_expr_attributes)]`, `#![feature(coroutine_trait)]`, `#![feature(gen_blocks)]`, `#![feature(async_iterator)]`, `#[test]`.
- Platform/configuration tokens seen in source: `linux`.
- Source size: 68 line(s), 2053 byte(s), from the listed file only.
