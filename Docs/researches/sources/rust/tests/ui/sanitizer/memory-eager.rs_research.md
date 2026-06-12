# Research: sources/rust/tests/ui/sanitizer/memory-eager.rs
## Purpose
This listed file exercises compiler sanitizer option, target, runtime, and diagnostic behavior for `memory-eager`. Source comments summarize the scenario as: FIXME the unoptimized case actually has that text in the output too, per <https://github.com/rust-lang/rust/pull/138759#issuecomment-3037186707> but doesn't seem to be getting picked up for some reason. For now we don't. In compiletest terms, it is expected to fail at runtime.

## Important APIs/Data Structures
- fn `random`
- Attributes present: `#![feature(core_intrinsics)]`, `#![no_main]`, `#[inline(never)]`, `#[no_mangle]`, `#[allow(invalid_value)]`.

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.
- Extern declarations or FFI attributes are parsed/type-checked as part of the compile-time path.

## Dependencies
- Imports: `std::hint::black_box`, `std::mem::MaybeUninit`.
- Notable library paths referenced: `std::mem`.

## Integration Points
- Compiler flags or environment directives are part of the contract: `compile-flags: -C unsafe-allow-abi-mismatch=sanitizer`, `[optimized]compile-flags: -Z sanitizer=memory -Zsanitizer-memory-track-origins -O`, `[unoptimized]compile-flags: -Z sanitizer=memory -Zsanitizer-memory-track-origins`.
- Revision-specific annotations mean the test is run in multiple compiletest configurations with different expected diagnostics.
- Target filters and needs directives constrain where the harness should run this test.

## Risks
- Stack-depth and overflow behavior depends on target stack probing, sanitizer/runtime options, and optimization level.
- Sanitizer tests depend on target support, LLVM flags, LTO mode, and runtime availability.

## Test/Build Signals
- Compiletest directives observed: `needs-sanitizer-support`, `needs-sanitizer-memory`, `compile-flags: -C unsafe-allow-abi-mismatch=sanitizer`, `revisions: unoptimized optimized`, `[optimized]compile-flags: -Z sanitizer=memory -Zsanitizer-memory-track-origins -O`, `[unoptimized]compile-flags: -Z sanitizer=memory -Zsanitizer-memory-track-origins`, `run-fail`, `error-pattern: MemorySanitizer: use-of-uninitialized-value`, `[optimized]error-pattern: Uninitialized value was created by an allocation`, `[optimized]error-pattern: in the stack frame`, `ignore-backends: gcc`.
- Inline diagnostic expectation markers: 0.
- Crate/item attributes influencing the build: `#![feature(core_intrinsics)]`, `#![no_main]`, `#[inline(never)]`, `#[no_mangle]`, `#[allow(invalid_value)]`.
- Source size: 45 line(s), 1484 byte(s), from the listed file only.
