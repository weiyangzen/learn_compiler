# Research: sources/rust/tests/ui/sanitizer/cfi/is-incompatible-with-kcfi.rs
## Purpose
This listed file exercises sanitizer CFI/KCFI compile-time option and type-metadata behavior for `is-incompatible-with-kcfi`. Source comments summarize the scenario as: Verifies that `-Zsanitizer=cfi` is incompatible with `-Zsanitizer=kcfi`.. In compiletest terms, it anchors one or more compiler diagnostics.

## Important APIs/Data Structures
- No named Rust API/data item is declared; the file is directive-driven or data-only.
- Attributes present: `#![feature(no_core)]`, `#![no_core]`, `#![no_main]`.

## Control Flow
- The file has minimal executable structure; its value is in directives, attributes, or textual content consumed by the UI harness.

## Dependencies
- No explicit imports or extern crates are visible; dependencies are primarily the language prelude, compiletest harness, and rustc diagnostics.

## Integration Points
- Compiler flags or environment directives are part of the contract: `[aarch64] compile-flags: --target aarch64-unknown-none`, `[x86_64] compile-flags: --target x86_64-unknown-none`, `compile-flags: -Clto -Cno-prepopulate-passes -Ctarget-feature=-crt-static -Zsanitizer=cfi -Zsanitizer=kcfi`.
- Revision-specific annotations mean the test is run in multiple compiletest configurations with different expected diagnostics.
- Target filters and needs directives constrain where the harness should run this test.

## Risks
- Sanitizer tests depend on target support, LLVM flags, LTO mode, and runtime availability.
- Inline `//~` expectations make wording/span changes visible even when the semantic behavior is unchanged.

## Test/Build Signals
- Compiletest directives observed: `revisions: aarch64 x86_64`, `[aarch64] compile-flags: --target aarch64-unknown-none`, `[aarch64] needs-llvm-components: aarch64`, `[x86_64] compile-flags: --target x86_64-unknown-none`, `[x86_64] needs-llvm-components: x86`, `compile-flags: -Clto -Cno-prepopulate-passes -Ctarget-feature=-crt-static -Zsanitizer=cfi -Zsanitizer=kcfi`, `ignore-backends: gcc`.
- Inline diagnostic expectation markers: 2.
- Crate/item attributes influencing the build: `#![feature(no_core)]`, `#![no_core]`, `#![no_main]`.
- Platform/configuration tokens seen in source: `aarch64`, `x86_64`.
- Source size: 16 line(s), 620 byte(s), from the listed file only.
