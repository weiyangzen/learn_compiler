# Research: sources/rust-clippy/tests/ui/fn_to_numeric_cast.rs

## Purpose
This UI test exercises `clippy::fn_to_numeric_cast`, `clippy::fn_to_numeric_cast_with_truncation` coverage for fn to numeric cast scenarios. Compiletest directives in the file further constrain how the test is built or compared.

## Important APIs/Data Structures
- Lint targets: clippy::fn_to_numeric_cast, clippy::fn_to_numeric_cast_with_truncation
- Functions: foo, test_function_to_numeric_cast, f, test_function_var_to_numeric_cast, fn_with_fn_args, main
- API families used: numeric casts/arithmetic

## Control Flow
- Entry/driver functions include foo, test_function_to_numeric_cast, test_function_var_to_numeric_cast, main, which group positive and negative lint examples.
- Most examples are not intended to execute meaningfully; they compile to expose Clippy diagnostics and non-diagnostics.

## Dependencies
- Crate attributes: #![warn(clippy::fn_to_numeric_cast, clippy::fn_to_numeric_cast_with_truncation)]; #![allow(function_casts_as_integer)]
- Compiletest directives: revisions: r32bit r64bit; [r32bit]ignore-bitwidth: 64; [r64bit]ignore-bitwidth: 32; no-rustfix

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::fn_to_numeric_cast, clippy::fn_to_numeric_cast_with_truncation, allowing the harness to run the focused scenario without external setup.

## Risks
- Revision-specific expectations mean the same source has multiple compiletest modes.

## Test/Build Signals
- Source size: 86 lines, 2318 bytes.
- File-level `//@` directives specify compile flags, revisions, aux crates, or normalization signals: revisions: r32bit r64bit; [r32bit]ignore-bitwidth: 64; [r64bit]ignore-bitwidth: 32; no-rustfix.
- Lint levels are declared with crate attributes, including #![warn(clippy::fn_to_numeric_cast, clippy::fn_to_numeric_cast_with_truncation)]; #![allow(function_casts_as_integer)].
- Inline comments mark expected behavior, including: Casting to usize is OK and should not warn; Cast `f` (a `FnDef`) to `fn()` should not warn.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
