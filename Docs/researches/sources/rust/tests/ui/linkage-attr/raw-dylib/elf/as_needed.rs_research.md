# Research: sources/rust/tests/ui/linkage-attr/raw-dylib/elf/as_needed.rs

## Purpose
Exercises ELF `raw-dylib` link modifiers, especially `+as-needed` and `-as-needed`, across revisions that should either link successfully or fail when missing libraries are retained. This source is a ELF raw-dylib linkage attribute test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![allow(incomplete_features)], #![feature(raw_dylib_elf)], #![cfg_attr(not(no_modifier), feature(native_link_modifiers_as_needed))]
- Linkage/FFI attributes and extern surfaces: extern ABI C, extern ABI C, extern ABI C
- Declared Rust items include fn main.

## Control Flow
- Compiletest first applies directives such as only-elf, needs-dynamic-linking, only-gnu, only-x86_64, revisions: as_needed no_as_needed no_modifier merge_1 merge_2 merge_3 merge_4, [as_needed] run-pass, [no_as_needed] run-fail, [no_modifier] run-pass.
- The same source is compiled under multiple revisions, so `cfg`/`cfg_attr` branches select different attributes or command-line expectations.
- At least one revision is expected to build and run successfully, making link/load behavior observable beyond type checking.
- At least one revision is expected to fail at runtime or link/load time, usually because a deliberately unavailable library or symbol remains required.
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
- Run-fail expectations can be affected by loader behavior or whether a missing symbol is eagerly or lazily resolved.

## Test/Build Signals
- Compiletest directives: only-elf, needs-dynamic-linking, only-gnu, only-x86_64, revisions: as_needed no_as_needed no_modifier merge_1 merge_2 merge_3 merge_4, [as_needed] run-pass, [no_as_needed] run-fail, [no_modifier] run-pass, [merge_1] run-fail, [merge_2] run-fail.
- Passing signal is successful compiletest execution under the selected mode and target filters.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
