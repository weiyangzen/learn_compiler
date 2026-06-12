# Research: sources/rust/tests/ui/sanitizer/cfg-khwasan.rs
## Purpose
This listed file exercises compiler sanitizer option, target, runtime, and diagnostic behavior for `cfg-khwasan`. Source comments summarize the scenario as: Verifies that when compiling with -Zsanitizer=kernel-hwaddress, the `#[cfg(sanitize = "hwaddress")]` attribute is configured.. In compiletest terms, it is expected to type-check/compile without diagnostics.

## Important APIs/Data Structures
- const `_`
- fn `main`
- Attributes present: `#![crate_type = "rlib"]`, `#![feature(cfg_sanitize, no_core)]`, `#![no_core]`, `#[cfg(sanitize = "hwaddress")]`.

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.

## Dependencies
- Imports: `minicore::*`.
- Extern crates: `minicore`.

## Integration Points
- Compiler flags or environment directives are part of the contract: `compile-flags: -Zsanitizer=kernel-hwaddress --target aarch64-unknown-none`.
- Target filters and needs directives constrain where the harness should run this test.

## Risks
- Sanitizer tests depend on target support, LLVM flags, LTO mode, and runtime availability.

## Test/Build Signals
- Compiletest directives observed: `add-minicore`, `check-pass`, `compile-flags: -Zsanitizer=kernel-hwaddress --target aarch64-unknown-none`, `needs-llvm-components: aarch64`, `ignore-backends: gcc`.
- Inline diagnostic expectation markers: 0.
- Crate/item attributes influencing the build: `#![crate_type = "rlib"]`, `#![feature(cfg_sanitize, no_core)]`, `#![no_core]`, `#[cfg(sanitize = "hwaddress")]`.
- Platform/configuration tokens seen in source: `aarch64`, `cfg(sanitize = "hwaddress")`.
- Source size: 20 line(s), 490 byte(s), from the listed file only.
