# Research: sources/rust/tests/ui-fulldeps/codegen-backend/hotplug.rs

## Purpose
This source is a full-dependency compiler UI coverage using rustc internals test focused on hotplug. Edition selection is explicit, so parser or lint behavior is expected to be edition-sensitive. The success condition is that rustdoc or rustc accepts the crate without unexpected diagnostics.

## Important APIs and Data Structures
The file declares few or no reusable Rust items; its important surface is the crate-level directives, doc comments, and expected diagnostics.
Attributes shape the test surface: `#![feature(no_core)`, `#![no_core`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The harness validates that command-line options, generated output mode, or pass/fail status matches the directives.

## Dependencies
Harness directives request auxiliary or external crates: `compile-flags: --crate-type=lib`. Because it is under `ui-fulldeps`, it may link against compiler crates and is sensitive to staged rustc-dev availability.

## Integration Points
Integration points are compiletest full-deps mode, rustc_driver/rustc_interface integration, and internal crate APIs.

## Risks
Edition-specific parser behavior can change the expected AST or warning set. Use of internal compiler crates makes the test sensitive to rustc crate API moves and bootstrap configuration. Feature-gate state is intentionally part of the expected result and may require stderr updates when stabilization changes.

## Test and Build Signals
Compiletest/rustdoc directives include `edition: 2021`, `build-pass`, `ignore-stage1 (requires matching sysroot built with in-tree compiler)`, `aux-codegen-backend: the_backend.rs`, `normalize-stdout: "libthe_backend.dylib" -> "libthe_backend.so"`, `normalize-stdout: "the_backend.dll" -> "libthe_backend.so"`, `compile-flags: --target arm-unknown-linux-gnueabi`, `needs-llvm-components: arm`, `revisions: normal dep bindep`, `compile-flags: --crate-type=lib`, plus 3 more directives. No inline `//~` diagnostic expectations were found in the source. Crate/item attributes observed include `#![feature(no_core)`, `#![no_core`. The file has 24 lines, giving a compact UI-test surface for golden-output review.
