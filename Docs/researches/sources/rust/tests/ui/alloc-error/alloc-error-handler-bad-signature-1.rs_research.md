# Research: sources/rust/tests/ui/alloc-error/alloc-error-handler-bad-signature-1.rs

## Purpose
This UI test covers allocation error handling for `alloc-error-handler-bad-signature-1`, including handler signatures, hooks, panic/backtrace behavior, or no_std/global allocator integration. Compiletest directives include `compile-flags:-C panic=abort`. Expected diagnostic annotations are present, so the file is at least partly a negative UI test.

## Important APIs/Data Structures
- function `fn oom(`
- function `fn panic(_: &core::panic::PanicInfo) -> !`
- Feature gates used: `alloc_error_handler`
- import `use core::alloc::Layout`
- attributes include `#![feature(alloc_error_handler)]`, `#[alloc_error_handler]`, `#[panic_handler]`

## Control Flow
- The file is primarily compile-time: parsing, type checking, linting, derive expansion, metadata generation, or codegen validation is the control path under test.
- Important assertion/call sites include `fn panic(_: &core::panic::PanicInfo) -> ! { loop {} }`
- Negative flow is driven by 2 expected diagnostic annotation(s), so success means the compiler rejects or warns at the intended locations.

## Dependencies
- compiletest directive `compile-flags:-C panic=abort`
- imports `use core::alloc::Layout`
- uses `#![no_std]`, so it depends on explicit core/lang-item, allocator, or panic-handler setup in the test crate
- uses `#![no_main]`, so entry point behavior is supplied manually or the crate is compile-only

## Integration Points
- Integrates allocator error handling with `#[global_allocator]`, `#[alloc_error_handler]`, panic behavior, and runtime backtrace/hook machinery.
- Compiletest consumes leading directives and inline `//~` annotations as the expected-output contract.

## Risks
- Uses unstable features, so gate names, diagnostics, or stabilization/removal can invalidate expected output.
- Diagnostic wording/span drift is a risk because stderr annotations usually compare exact labels and locations.
- Allocator failure behavior can be platform/runtime dependent; tests must preserve deterministic allocation sizes, panic settings, and environment assumptions.

## Test/Build Signals
- Primary test signals: `compile-flags:-C panic=abort`
- Expected diagnostics are part of the pass condition (2 annotation(s) found).
- The source has 18 line(s), keeping the regression surface compact and reviewable.
