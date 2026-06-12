# Research: sources/rust/tests/ui/sanitizer/memory-passing.rs
## Purpose
This listed file exercises compiler sanitizer option, target, runtime, and diagnostic behavior for `memory-passing`. Source comments summarize the scenario as: This test case intentionally limits the usage of the std, since it will be linked with an uninstrumented version of it.. In compiletest terms, it is expected to compile and run successfully.

## Important APIs/Data Structures
- fn `calling_black_box_on_zst_ok`
- Attributes present: `#![allow(invalid_value)]`, `#![no_main]`, `#[no_mangle]`.

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.
- Extern declarations or FFI attributes are parsed/type-checked as part of the compile-time path.

## Dependencies
- Imports: `std::hint::black_box`.

## Integration Points
- Compiler flags or environment directives are part of the contract: `compile-flags: -C unsafe-allow-abi-mismatch=sanitizer`, `[optimized]compile-flags: -Z sanitizer=memory -Zsanitizer-memory-track-origins -O`, `[unoptimized]compile-flags: -Z sanitizer=memory -Zsanitizer-memory-track-origins`.
- Revision-specific annotations mean the test is run in multiple compiletest configurations with different expected diagnostics.
- Target filters and needs directives constrain where the harness should run this test.

## Risks
- Sanitizer tests depend on target support, LLVM flags, LTO mode, and runtime availability.

## Test/Build Signals
- Compiletest directives observed: `needs-sanitizer-support`, `needs-sanitizer-memory`, `compile-flags: -C unsafe-allow-abi-mismatch=sanitizer`, `revisions: unoptimized optimized`, `[optimized]compile-flags: -Z sanitizer=memory -Zsanitizer-memory-track-origins -O`, `[unoptimized]compile-flags: -Z sanitizer=memory -Zsanitizer-memory-track-origins`, `run-pass`.
- Inline diagnostic expectation markers: 0.
- Crate/item attributes influencing the build: `#![allow(invalid_value)]`, `#![no_main]`, `#[no_mangle]`.
- Source size: 33 line(s), 958 byte(s), from the listed file only.
