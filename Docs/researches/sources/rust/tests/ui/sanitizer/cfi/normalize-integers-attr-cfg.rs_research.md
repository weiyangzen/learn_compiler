# Research: sources/rust/tests/ui/sanitizer/cfi/normalize-integers-attr-cfg.rs
## Purpose
This listed file exercises sanitizer CFI/KCFI compile-time option and type-metadata behavior for `normalize-integers-attr-cfg`. Source comments summarize the scenario as: Verifies that when compiling with `-Zsanitizer-cfi-normalize-integers` the `#[cfg(sanitizer_cfi_normalize_integers)]` attribute is configured.. In compiletest terms, it is expected to type-check/compile without diagnostics.

## Important APIs/Data Structures
- fn `main`
- Attributes present: `#![feature(cfg_sanitizer_cfi)]`, `#[cfg(sanitizer_cfi_normalize_integers)]`.

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.

## Dependencies
- No explicit imports or extern crates are visible; dependencies are primarily the language prelude, compiletest harness, and rustc diagnostics.

## Integration Points
- Compiler flags or environment directives are part of the contract: `compile-flags: -Clto -Cno-prepopulate-passes -Ctarget-feature=-crt-static -Zsanitizer=cfi -Zsanitizer-cfi-normalize-integers -C unsafe-allow-abi-mismatch=sanitizer,sanitizer-cfi-normalize-integers`.
- Target filters and needs directives constrain where the harness should run this test.

## Risks
- Sanitizer tests depend on target support, LLVM flags, LTO mode, and runtime availability.

## Test/Build Signals
- Compiletest directives observed: `needs-sanitizer-cfi`, `check-pass`, `compile-flags: -Clto -Cno-prepopulate-passes -Ctarget-feature=-crt-static -Zsanitizer=cfi -Zsanitizer-cfi-normalize-integers -C unsafe-allow-abi-mismatch=sanitizer,sanitizer-cfi-normalize-integers`.
- Inline diagnostic expectation markers: 0.
- Crate/item attributes influencing the build: `#![feature(cfg_sanitizer_cfi)]`, `#[cfg(sanitizer_cfi_normalize_integers)]`.
- Platform/configuration tokens seen in source: `cfg(sanitizer_cfi_normalize_integers)`.
- Source size: 11 line(s), 479 byte(s), from the listed file only.
