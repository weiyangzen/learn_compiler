# Research: sources/rust/tests/ui/sanitizer/cfg-kasan.rs
## Purpose
This listed file exercises compiler sanitizer option, target, runtime, and diagnostic behavior for `cfg-kasan`. Source comments summarize the scenario as: Verifies that when compiling with -Zsanitizer=kernel-address, the `#[cfg(sanitize = "address")]` attribute is configured.. In compiletest terms, it is expected to type-check/compile without diagnostics.

## Important APIs/Data Structures
- const `_`
- fn `main`
- Attributes present: `#![crate_type = "rlib"]`, `#![feature(cfg_sanitize, no_core)]`, `#![no_core]`, `#[cfg(sanitize = "address")]`.

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.

## Dependencies
- Imports: `minicore::*`.
- Extern crates: `minicore`.

## Integration Points
- Compiler flags or environment directives are part of the contract: `compile-flags: -Zsanitizer=kernel-address`, `[aarch64] compile-flags: --target aarch64-unknown-none`, `[riscv64imac] compile-flags: --target riscv64imac-unknown-none-elf`, `[riscv64gc] compile-flags: --target riscv64gc-unknown-none-elf`, `[x86_64] compile-flags: --target x86_64-unknown-none`.
- Revision-specific annotations mean the test is run in multiple compiletest configurations with different expected diagnostics.
- Target filters and needs directives constrain where the harness should run this test.

## Risks
- Sanitizer tests depend on target support, LLVM flags, LTO mode, and runtime availability.

## Test/Build Signals
- Compiletest directives observed: `add-minicore`, `check-pass`, `compile-flags: -Zsanitizer=kernel-address`, `revisions: aarch64 riscv64imac riscv64gc x86_64`, `[aarch64] compile-flags: --target aarch64-unknown-none`, `[aarch64] needs-llvm-components: aarch64`, `[riscv64imac] compile-flags: --target riscv64imac-unknown-none-elf`, `[riscv64imac] needs-llvm-components: riscv`, `[riscv64gc] compile-flags: --target riscv64gc-unknown-none-elf`, `[riscv64gc] needs-llvm-components: riscv`, `[x86_64] compile-flags: --target x86_64-unknown-none`, `[x86_64] needs-llvm-components: x86`, plus 1 more.
- Inline diagnostic expectation markers: 0.
- Crate/item attributes influencing the build: `#![crate_type = "rlib"]`, `#![feature(cfg_sanitize, no_core)]`, `#![no_core]`, `#[cfg(sanitize = "address")]`.
- Platform/configuration tokens seen in source: `aarch64`, `cfg(sanitize = "address")`, `x86_64`.
- Source size: 28 line(s), 892 byte(s), from the listed file only.
