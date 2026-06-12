# Research: sources/rust/tests/ui-fulldeps/mod_dir_simple/test.rs

## Purpose
This source is a full-dependency compiler UI coverage using rustc internals test focused on test. The success condition is that rustdoc or rustc accepts the crate without unexpected diagnostics.

## Important APIs and Data Structures
Primary declared Rust items are `fn foo`.
Representative first code token: `pub fn foo() -> isize { 10 }`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`fn foo`) create the namespace, type, or diagnostic context under test. The harness validates that command-line options, generated output mode, or pass/fail status matches the directives.

## Dependencies
Because it is under `ui-fulldeps`, it may link against compiler crates and is sensitive to staged rustc-dev availability.

## Integration Points
Integration points are compiletest full-deps mode, rustc_driver/rustc_interface integration, and internal crate APIs.

## Risks
Use of internal compiler crates makes the test sensitive to rustc crate API moves and bootstrap configuration.

## Test and Build Signals
Compiletest/rustdoc directives include `run-pass`. No inline `//~` diagnostic expectations were found in the source. The file has 3 lines, giving a compact UI-test surface for golden-output review.
