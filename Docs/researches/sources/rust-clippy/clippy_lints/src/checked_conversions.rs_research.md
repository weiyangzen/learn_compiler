# Research: sources/rust-clippy/clippy_lints/src/checked_conversions.rs

## Purpose
This file implements `CHECKED_CONVERSIONS`, a pedantic lint that detects manual integer range checks before casts and suggests `TryFrom::try_from(...).is_ok()`.

## Important APIs and Data Structures
- `CheckedConversions { msrv }` is the lint pass state.
- `Conversion` stores the conversion kind, the expression being checked, and an optional target type.
- `ConversionType` classifies signed-to-unsigned, signed-to-signed, and unsigned-source conversions.
- `read_le_ge`, `check_upper_bound`, `check_lower_bound`, `check_lower_bound_zero`, and `check_lower_bound_min` normalize comparison forms.
- `get_types_from_cast`, `get_implementing_type`, and `int_ty_to_sym` parse expressions such as `i32::MAX as u32`, `u32::from(i16::MAX)`, and associated min/max constants.

## Control Flow
`check_expr` looks for a binary comparison or an `&&` pair of comparisons. It normalizes `<=` and `>=`, ignores external macros and const contexts, and then tries to identify upper and lower bounds compatible with a fallible conversion. Single upper-bound checks are only accepted for unsigned-source conversions. Paired bounds must refer to the same expression and compatible target type. If the configured MSRV supports `TryFrom`, the pass emits a suggestion of the form `Target::try_from(expr).is_ok()`.

## Dependencies
The file uses `clippy_config::Conf` for MSRV, `clippy_utils` for diagnostics, snippets, expression equality, integer literal checks, const-context detection, and symbols. It uses rustc HIR expression and type path structures plus `SyntaxContext`.

## Integration Points
The lint is a standalone `LateLintPass` registered with `impl_lint_pass!`. It integrates with the diagnostics system through `CHECKED_CONVERSIONS` and with MSRV configuration through `CheckedConversions::new`.

## Risks
The parser is syntax-driven and recognizes only specific shapes of bounds checks. It can miss equivalent expressions with variables, helper constants, casts written differently, or newer integer APIs. The suggestion is only correct when both comparisons constrain the same expression and target type, so compatibility checks are central to avoiding false positives.

## Test and Build Signals
Tests should cover upper-only unsigned checks, paired signed lower and upper bounds, min/max associated constants, legacy `min_value` and `max_value` calls, swapped comparison operands, external macro suppression, const contexts, and MSRV gating. Build signals include changes in rustc HIR `QPath`, integer symbol names, or `TryFrom` MSRV constants.
