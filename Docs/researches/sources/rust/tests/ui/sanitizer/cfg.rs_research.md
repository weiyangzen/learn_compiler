# Research: sources/rust/tests/ui/sanitizer/cfg.rs
## Purpose
This listed file exercises compiler sanitizer option, target, runtime, and diagnostic behavior for `cfg`. Source comments summarize the scenario as: Verifies that when compiling with -Zsanitizer=option, the `#[cfg(sanitize = "option")]` attribute is configured.. In compiletest terms, it is expected to type-check/compile without diagnostics.

## Important APIs/Data Structures
- fn `main`
- fn `main`
- fn `main`
- fn `main`
- fn `main`
- fn `main`
- fn `check`
- Attributes present: `#![feature(cfg_sanitize, no_core)]`, `#![crate_type="lib"]`, `#![no_core]`, `#[cfg(all(sanitize = "address", address))]`, `#[cfg(all(sanitize = "cfi", cfi))]`, `#[cfg(all(sanitize = "kcfi", kcfi))]`, `#[cfg(all(sanitize = "leak", leak))]`, `#[cfg(all(sanitize = "memory", memory))]`, `#[cfg(all(sanitize = "thread", thread))]`.

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.

## Dependencies
- Imports: `minicore::*`.
- Extern crates: `minicore`.

## Integration Points
- Compiler flags or environment directives are part of the contract: `compile-flags: -Ctarget-feature=-crt-static`, `[address]compile-flags: -Zsanitizer=address`, `[cfi]compile-flags: -Zsanitizer=cfi`, `[cfi]compile-flags: -Clto -Ccodegen-units=1`, `[kcfi]compile-flags: -Zsanitizer=kcfi --target x86_64-unknown-none`, `[kcfi]compile-flags: -C panic=abort`, `[leak]compile-flags: -Zsanitizer=leak`, `[memory]compile-flags: -Zsanitizer=memory`, plus 1 more.
- Revision-specific annotations mean the test is run in multiple compiletest configurations with different expected diagnostics.
- Target filters and needs directives constrain where the harness should run this test.

## Risks
- Sanitizer tests depend on target support, LLVM flags, LTO mode, and runtime availability.

## Test/Build Signals
- Compiletest directives observed: `add-minicore`, `check-pass`, `revisions: address cfi kcfi leak memory thread`, `compile-flags: -Ctarget-feature=-crt-static`, `[address]needs-sanitizer-address`, `[address]compile-flags: -Zsanitizer=address`, `[cfi]needs-sanitizer-cfi`, `[cfi]compile-flags: -Zsanitizer=cfi`, `[cfi]compile-flags: -Clto -Ccodegen-units=1`, `[kcfi]needs-llvm-components: x86`, `[kcfi]compile-flags: -Zsanitizer=kcfi --target x86_64-unknown-none`, `[kcfi]compile-flags: -C panic=abort`, plus 7 more.
- Inline diagnostic expectation markers: 0.
- Crate/item attributes influencing the build: `#![feature(cfg_sanitize, no_core)]`, `#![crate_type="lib"]`, `#![no_core]`, `#[cfg(all(sanitize = "address", address))]`, `#[cfg(all(sanitize = "cfi", cfi))]`, `#[cfg(all(sanitize = "kcfi", kcfi))]`, `#[cfg(all(sanitize = "leak", leak))]`, `#[cfg(all(sanitize = "memory", memory))]`, `#[cfg(all(sanitize = "thread", thread))]`.
- Platform/configuration tokens seen in source: `cfg(all(sanitize = "address", address)`, `cfg(all(sanitize = "cfi", cfi)`, `cfg(all(sanitize = "kcfi", kcfi)`, `cfg(all(sanitize = "leak", leak)`, `cfg(all(sanitize = "memory", memory)`, `cfg(all(sanitize = "thread", thread)`, `cfg(sanitize = "option")`, `x86_64`.
- Source size: 51 line(s), 1325 byte(s), from the listed file only.
