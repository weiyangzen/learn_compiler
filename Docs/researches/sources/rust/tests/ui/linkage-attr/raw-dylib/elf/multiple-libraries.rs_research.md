# Research: sources/rust/tests/ui/linkage-attr/raw-dylib/elf/multiple-libraries.rs

## Purpose
Checks how multiple ELF raw-dylib libraries are represented and merged in native-link metadata. This source is a ELF raw-dylib linkage attribute test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![feature(raw_dylib_elf)], #![allow(incomplete_features)]
- Linkage/FFI attributes and extern surfaces: extern ABI C, extern ABI C
- Declared Rust items include fn meooooooooooooooow, fn woooooooooooooooooof, fn main.

## Control Flow
- Compiletest first applies directives such as only-elf, needs-dynamic-linking, only-gnu, only-x86_64, revisions: with without, [without] build-fail, [without] regex-error-pattern:error: linking with `.*` failed, [without] dont-check-compiler-stderr.
- The same source is compiled under multiple revisions, so `cfg`/`cfg_attr` branches select different attributes or command-line expectations.
- The test primarily validates successful compilation without relying on runtime behavior.
- The crate entry point is `main`; it either stays empty or performs the minimal calls/comparisons needed to trigger the lint or linker path.

## Dependencies
- needs-dynamic-linking
- Target dependency on ELF dynamic linking and, for several tests, GNU x86_64 behavior.

## Integration Points
- Integrates with rustc native library metadata lowering, raw-dylib validation, import-library generation, and final linker invocation.
- Revision names are public integration points because they drive `cfg` values and expected stderr/run outcomes.

## Risks
- Platform availability is fragile: target filters, external tools such as dlltool, and linker support must match the compiletest directives.
- Feature gates are intentional; stabilizing, renaming, or removing a feature gate changes the expected behavior.
- Unsafe/FFI constructs are present only to exercise compiler validation and should not be treated as production-safe examples.

## Test/Build Signals
- Compiletest directives: only-elf, needs-dynamic-linking, only-gnu, only-x86_64, revisions: with without, [without] regex-error-pattern:error: linking with `.*` failed, [with] build-pass.
- Expected diagnostics include //[without]~? ERROR linking with `.
- Passing signal is successful compiletest execution under the selected mode and target filters.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
