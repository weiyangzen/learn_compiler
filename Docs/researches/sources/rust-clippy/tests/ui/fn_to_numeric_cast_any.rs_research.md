# Research: sources/rust-clippy/tests/ui/fn_to_numeric_cast_any.rs

## Purpose
This UI test exercises `clippy::fn_to_numeric_cast_any`, `clippy::fn_to_numeric_cast`, `clippy::fn_to_numeric_cast_with_truncation` coverage for fn to numeric cast any scenarios. Compiletest directives in the file further constrain how the test is built or compared.

## Important APIs/Data Structures
- Lint targets: clippy::fn_to_numeric_cast_any, clippy::fn_to_numeric_cast, clippy::fn_to_numeric_cast_with_truncation
- Functions: foo, generic_foo, static_method, fn_pointer_to_integer, static_method_to_integer, fn_with_fn_arg, fn_with_generic_static_trait_method, closure_to_fn_to_integer, fn_to_raw_ptr, cast_fn_to_self, cast_generic_to_concrete, cast_closure_to_fn
- Structs: Struct
- Traits: Trait
- Impl blocks: Trait for Struct
- API families used: numeric casts/arithmetic, pointer/raw APIs

## Control Flow
- Entry/driver functions include foo, main, which group positive and negative lint examples.
- Loops or iterator chains provide the main behavioral path used by the lint under test.

## Dependencies
- Crate attributes: #![warn(clippy::fn_to_numeric_cast_any)]; #![allow(clippy::fn_to_numeric_cast, clippy::fn_to_numeric_cast_with_truncation)]; #![allow(function_casts_as_integer)]
- Compiletest directives: no-rustfix

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::fn_to_numeric_cast_any, clippy::fn_to_numeric_cast, clippy::fn_to_numeric_cast_with_truncation, allowing the harness to run the focused scenario without external setup.

## Risks
- Unsafe or raw-pointer cases are present; preserving type and ownership semantics matters more than cosmetic rewrites.

## Test/Build Signals
- Source size: 104 lines, 2083 bytes.
- File-level `//@` directives specify compile flags, revisions, aux crates, or normalization signals: no-rustfix.
- Lint levels are declared with crate attributes, including #![warn(clippy::fn_to_numeric_cast_any)]; #![allow(clippy::fn_to_numeric_cast, clippy::fn_to_numeric_cast_with_truncation)]; #![allow(function_casts_as_integer)].
- Inline comments mark expected behavior, including: Casting to the same function pointer type should be permitted.; Casting to a more concrete function pointer type should be permitted.; Casting a closure to a function pointer should be permitted..
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
