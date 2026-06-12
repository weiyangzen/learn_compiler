# Research: sources/rust/src/tools/miri/tests/fail/miri_start_wrong_sig.rs

## Purpose
This failing test exercises a focused Miri regression case. The expected diagnostic centers on mismatched types. Key exercised mechanisms include no_mangle, panic, abort, write, no_std, and no_main.

## Important APIs/data structures
Declared items: `fn miri_start() -> isize`, and `fn panic_handler(_: &core::panic::PanicInfo) -> !`. Important exercised APIs/constructs: `no_mangle`, `panic`, `abort`, `write`, `no_std`, `no_main`, and `miri_start`.

## Control flow
Execution enters `miri_start`, and `#![no_main]` custom entry and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `miri_start`, `writeln`, `unwrap`, and `panic_handler`. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: `use core::fmt::Write`, `path module utils from ../utils/mod.no_std.rs`, and `mod utils`. Crate/item attributes include `no_main`, `no_std`, `path = "../utils/mod.no_std.rs"`, `no_mangle`, and `panic_handler`. Semantic dependencies include `no_mangle`, `panic`, `abort`, `write`, `no_std`, `no_main`, and `miri_start`.

## Integration points
Miri compiletest fail harness and stderr pattern matching, inline `//~ ERROR` annotations that bind source locations to diagnostics, and shared Miri test utilities imported by path.

## Risks
The fixture is a narrow regression test, so its value depends on preserving the exact harness expectation. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `ERROR: mismatched types`. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
