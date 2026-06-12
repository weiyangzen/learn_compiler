# Research: sources/rust/src/tools/miri/tests/fail/panic/no_std.rs

## Purpose
This failing test exercises Miri panic and unwind handling, including abort mode, bad unwind paths, double panic, thread-local drops, and no_std panic entry points. The expected diagnostic centers on the program aborted execution. Key exercised mechanisms include no_mangle, intrinsics, panic, abort, write, and no_std.

## Important APIs/data structures
Declared items: `fn miri_start(_argc: isize, _argv: *const *const u8) -> isize`, and `fn panic_handler(panic_info: &core::panic::PanicInfo) -> !`. Important exercised APIs/constructs: `no_mangle`, `intrinsics`, `panic`, `abort`, `write`, `no_std`, `no_main`, and `miri_start`.

## Control flow
Execution enters `miri_start`, and `#![no_main]` custom entry and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `miri_start`, `panic`, `panic_handler`, `writeln`, `ok`, and `core::intrinsics::abort`. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: `use core::fmt::Write`, `path module utils from ../../utils/mod.no_std.rs`, and `mod utils`. Crate/item attributes include `feature(core_intrinsics)`, `no_std`, `no_main`, `path = "../../utils/mod.no_std.rs"`, `no_mangle`, and `panic_handler`. Semantic dependencies include `no_mangle`, `intrinsics`, `panic`, `abort`, `write`, `no_std`, `no_main`, and `miri_start`.

## Integration points
Miri compiletest fail harness and stderr pattern matching, inline `//~ ERROR` annotations that bind source locations to diagnostics, shared Miri test utilities imported by path, and Rust intrinsic lowering as interpreted by Miri.

## Risks
Panic tests depend on panic strategy, unwind support, and drop order, so harness flags and target defaults are part of the behavior being validated. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `ERROR: the program aborted execution`. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
