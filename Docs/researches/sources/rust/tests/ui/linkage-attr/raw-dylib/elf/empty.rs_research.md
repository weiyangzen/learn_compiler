# Research: sources/rust/tests/ui/linkage-attr/raw-dylib/elf/empty.rs

## Purpose
Checks that an empty ELF `raw-dylib` extern block is accepted when gated by the experimental ELF raw-dylib feature. This source is a ELF raw-dylib linkage attribute test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![allow(incomplete_features)], #![feature(raw_dylib_elf)]
- Linkage/FFI attributes and extern surfaces: extern ABI C, link(name = "hack", kind = "raw-dylib")
- Declared Rust items include fn main.

## Control Flow
- Compiletest first applies directives such as only-x86_64-unknown-linux-gnu, needs-dynamic-linking, build-pass.
- The test primarily validates successful compilation without relying on runtime behavior.
- The crate entry point is `main`; it either stays empty or performs the minimal calls/comparisons needed to trigger the lint or linker path.

## Dependencies
- needs-dynamic-linking
- Target dependency on ELF dynamic linking and, for several tests, GNU x86_64 behavior.

## Integration Points
- Integrates with rustc native library metadata lowering, raw-dylib validation, import-library generation, and final linker invocation.
- The test is sensitive to how rustc translates attributes or `-C` options into native linker arguments.

## Risks
- Platform availability is fragile: target filters, external tools such as dlltool, and linker support must match the compiletest directives.
- Feature gates are intentional; stabilizing, renaming, or removing a feature gate changes the expected behavior.
- Unsafe/FFI constructs are present only to exercise compiler validation and should not be treated as production-safe examples.

## Test/Build Signals
- Compiletest directives: only-x86_64-unknown-linux-gnu, needs-dynamic-linking, build-pass.
- Passing signal is successful compiletest execution under the selected mode and target filters.
