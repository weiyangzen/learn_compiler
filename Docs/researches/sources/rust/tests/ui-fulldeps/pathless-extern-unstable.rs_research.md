# Research: sources/rust/tests/ui-fulldeps/pathless-extern-unstable.rs

## Purpose
This source is a full-dependency compiler UI coverage using rustc internals test focused on pathless extern unstable. Edition selection is explicit, so parser or lint behavior is expected to be edition-sensitive.
Key local themes: `rustc_private`.

## Important APIs and Data Structures
Primary declared Rust items are `fn main`.
Representative first code token: `pub use rustc_middle;`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`fn main`) create the namespace, type, or diagnostic context under test. The harness validates that command-line options, generated output mode, or pass/fail status matches the directives.

## Dependencies
Harness directives request auxiliary or external crates: `compile-flags:--extern rustc_middle`. Rust dependencies/imports visible in the source include `pub use rustc_middle;`. Because it is under `ui-fulldeps`, it may link against compiler crates and is sensitive to staged rustc-dev availability.

## Integration Points
Integration points are compiletest full-deps mode, rustc_driver/rustc_interface integration, and internal crate APIs.

## Risks
Edition-specific parser behavior can change the expected AST or warning set. Use of internal compiler crates makes the test sensitive to rustc crate API moves and bootstrap configuration. Feature-gate state is intentionally part of the expected result and may require stderr updates when stabilization changes.

## Test and Build Signals
Compiletest/rustdoc directives include `edition:2018`, `compile-flags:--extern rustc_middle`. No inline `//~` diagnostic expectations were found in the source. The file has 9 lines, giving a compact UI-test surface for golden-output review.
