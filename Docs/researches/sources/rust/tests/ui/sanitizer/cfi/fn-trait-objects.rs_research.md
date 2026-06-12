# Research: sources/rust/tests/ui/sanitizer/cfi/fn-trait-objects.rs
## Purpose
This listed file exercises sanitizer CFI/KCFI compile-time option and type-metadata behavior for `fn-trait-objects`. Source comments summarize the scenario as: Verifies that types that implement the Fn, FnMut, or FnOnce traits can be called through their trait methods.. In compiletest terms, it is expected to compile and run successfully.

## Important APIs/Data Structures
- fn `foo`
- fn `test_fn_trait`
- fn `test_fnmut_trait`
- fn `test_fnonce_trait`
- Attributes present: `#![feature(fn_traits)]`, `#![feature(unboxed_closures)]`, `#[test]`.

## Control Flow
- The file is mostly declarative: rustc parses the listed items, resolves names/types, and compares diagnostics against annotations.

## Dependencies
- No explicit imports or extern crates are visible; dependencies are primarily the language prelude, compiletest harness, and rustc diagnostics.

## Integration Points
- Compiler flags or environment directives are part of the contract: `compile-flags: -Ctarget-feature=-crt-static -Ccodegen-units=1 -Clto -Cprefer-dynamic=off -Copt-level=0 -Zsanitizer=cfi -Cunsafe-allow-abi-mismatch=sanitizer --test`.
- Target filters and needs directives constrain where the harness should run this test.

## Risks
- Sanitizer tests depend on target support, LLVM flags, LTO mode, and runtime availability.

## Test/Build Signals
- Compiletest directives observed: `needs-sanitizer-cfi`, `only-linux`, `ignore-backends: gcc`, `compile-flags: -Ctarget-feature=-crt-static -Ccodegen-units=1 -Clto -Cprefer-dynamic=off -Copt-level=0 -Zsanitizer=cfi -Cunsafe-allow-abi-mismatch=sanitizer --test`, `run-pass`.
- Inline diagnostic expectation markers: 0.
- Crate/item attributes influencing the build: `#![feature(fn_traits)]`, `#![feature(unboxed_closures)]`, `#[test]`.
- Platform/configuration tokens seen in source: `linux`.
- Source size: 32 line(s), 804 byte(s), from the listed file only.
