# Research: sources/rust-clippy/clippy_lints/src/casts/confusing_method_to_numeric_cast.rs

## Purpose

`confusing_method_to_numeric_cast.rs` implements the check for method items cast to numeric types where an associated constant such as `MAX` or `MIN` was probably intended.

## Important APIs/Data Structures

The public entry is `check(cx, expr, cast_expr, cast_from, cast_to)`. Helpers include `get_primitive_ty_name` and `get_const_name_and_ty_name`, which map primitive numeric types and method names to clearer constant references.

## Control Flow

`check` looks for function-definition values from primitive numeric inherent methods being cast to numeric targets. When it can identify a confusing method/constant pair, it emits a diagnostic suggesting the associated constant path instead of casting the method item.

## Dependencies

Dependencies include Clippy diagnostics and symbols, rustc HIR expressions and paths, type APIs for primitive types and function definitions, and the parent lint constant from `casts/mod.rs`.

## Integration Points

The casts dispatcher calls this before numeric cast subchecks, so it catches method-item casts that otherwise look like function-to-number casts.

## Risks

Risks include diagnostic-name and primitive-type matching drift. The lint should not fire for deliberate function pointer casts or unrelated associated functions.

## Test/Build Signals

Build signals are successful compilation with current primitive type APIs. Tests should cover primitive `max`/`min` method item casts, intended constants, unrelated methods, closures/functions, and nonnumeric targets.
