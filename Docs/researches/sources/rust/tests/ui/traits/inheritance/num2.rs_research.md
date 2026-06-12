# Research: sources/rust/tests/ui/traits/inheritance/num2.rs
## Purpose
This Rust UI test exercises supertrait inheritance in `sources/rust/tests/ui/traits/inheritance/num2.rs`. Its expected harness mode is run-pass, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. An in-file comment frames the scenario as: A more complex example of numeric extensions

## Important APIs/Data Structures
- Line 4: `trait TypeExt`.
- Line 22: `trait NumExt`.
- Line 40: `trait UnSignedExt`.
- Line 49: `trait SignedExt`.
- Line 61: `trait IntegerExt`.
- Line 76: `trait FloatExt`.
- Line 82: `fn test_float_ext`.
- Line 84: `fn main`.
- Line 6: `impl TypeExt for u8`.
- Line 7: `impl TypeExt for u16`.
- Line 8: `impl TypeExt for u32`.
- Line 9: `impl TypeExt for u64`.
- Line 10: `impl TypeExt for usize`.
- Line 12: `impl TypeExt for i8`.
- Line 13: `impl TypeExt for i16`.
- Line 14: `impl TypeExt for i32`.
- Line 15: `impl TypeExt for i64`.
- Line 16: `impl TypeExt for isize`.
- Line 18: `impl TypeExt for f32`.
- Line 19: `impl TypeExt for f64`.
- 36 additional impl headers are present in the source.
- Line 82: associated or free item `test_float_ext`.

## Control Flow
- Execution or type checking enters `main` at line 84, where the fixture instantiates the relevant obligations.
- Generic parameters are instantiated through impls/functions so inference and well-formedness can be observed.
- The fixture should type-check or run through the UI harness without annotated compiler diagnostics.

## Dependencies
- No explicit imports, external crates, modules, or auxiliary-build directives were detected; dependencies are the compiler prelude/core/std selected by the harness.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.

## Test/Build Signals
- Harness directive: `//@ run-pass`.
- Inferred test mode: `run-pass`.
- No inline `//~` diagnostics were found, so successful checking/running is the primary signal.
