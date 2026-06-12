# Research: sources/rust/tests/ui/sanitizer/issue-72154-address-lifetime-markers.rs
## Purpose
This listed file exercises compiler sanitizer option, target, runtime, and diagnostic behavior for `issue-72154-address-lifetime-markers`. Source comments summarize the scenario as: Regression test for issue 72154, where the use of AddressSanitizer enabled emission of lifetime markers during codegen, while at the same time asking always inliner pass not to insert them.  This eventually lead to a. In compiletest terms, it is expected to compile and run successfully.

## Important APIs/Data Structures
- struct `Wrap`
- impl block
- fn `assume_init`
- fn `main`
- Attributes present: `#[inline(always)]`.

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.

## Dependencies
- No explicit imports or extern crates are visible; dependencies are primarily the language prelude, compiletest harness, and rustc diagnostics.

## Integration Points
- Compiler flags or environment directives are part of the contract: `compile-flags: -Copt-level=0 -Zsanitizer=address -C unsafe-allow-abi-mismatch=sanitizer`.
- Target filters and needs directives constrain where the harness should run this test.

## Risks
- Sanitizer tests depend on target support, LLVM flags, LTO mode, and runtime availability.

## Test/Build Signals
- Compiletest directives observed: `needs-sanitizer-support`, `needs-sanitizer-address`, `ignore-cross-compile`, `compile-flags: -Copt-level=0 -Zsanitizer=address -C unsafe-allow-abi-mismatch=sanitizer`, `run-pass`.
- Inline diagnostic expectation markers: 0.
- Crate/item attributes influencing the build: `#[inline(always)]`.
- Source size: 32 line(s), 781 byte(s), from the listed file only.
