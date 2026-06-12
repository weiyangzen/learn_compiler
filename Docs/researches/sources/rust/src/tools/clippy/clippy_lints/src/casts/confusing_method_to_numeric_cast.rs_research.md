# Research: sources/rust/src/tools/clippy/clippy_lints/src/casts/confusing_method_to_numeric_cast.rs

## Purpose
This file implements `CONFUSING_METHOD_TO_NUMERIC_CAST`, detecting casts of primitive method pointers such as `u16::max as usize` where an associated constant may have been intended.

## Important APIs/data structures
Helpers include `get_primitive_ty_name`, `get_const_name_and_ty_name`, and the public `check`. The code uses method diagnostic names, generic arguments, primitive type names, and method symbols to map methods like `min` and `max` to constants like `MIN` and `MAX`.

## Control flow
The check looks for a function item cast to an integer where the source expression resolves to a primitive method pointer with a confusing constant-like name. If it can infer an associated constant alternative, it emits a diagnostic with a verbose suggestion to use the constant path instead of the method pointer.

## Dependencies
It depends on rustc type resolution, diagnostic item names, `DefId`, `GenericArg`, symbols, snippets, and Clippy diagnostics.

## Integration points
`casts/mod.rs` invokes it for explicit casts before the general function-pointer numeric cast lints, allowing this more specific lint to explain likely user intent.

## Risks
The lint must distinguish trait methods on primitive types from unrelated functions with the same name. Suggestions depend on diagnostic names and generic argument structure, which can change with rustc internals.

## Test/build signals
Tests should cover primitive `min`/`max` casts, intended associated constants, non-primitive methods, function calls with parentheses, and interaction with function-pointer cast lints.
