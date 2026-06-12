# Research: sources/rust/compiler/rustc_builtin_macros/src/deriving/mod.rs

## Purpose
Defines the module structure and common helpers for builtin derive implementations.

## Important APIs/Data Structures
- Macros `path_local!`, `pathvec_std!`, and `path_std!` simplify compact derive path construction.
- `BuiltinDeriveFn` is the function signature for derive expanders.
- `BuiltinDerive` implements `MultiItemModifier` to adapt derive functions to macro expansion.
- Helpers `call_intrinsic`, `call_unreachable`, and `assert_ty_bounds` build common AST snippets.

## Control Flow
`BuiltinDerive::expand` applies def-site context to the derive span, normalizes statement-item input into item form, invokes the concrete builtin derive function, and wraps generated items back into statements when necessary. Helper functions construct intrinsic calls and type-only assertion lets for derive-specific code.

## Dependencies
Depends on rustc AST, `Annotatable`, `ExtCtxt`, `MultiItemModifier`, `ExpandResult`, symbols, and `thin_vec`. It publicly wires submodules for bounds, clone, cmp derives, coerce_pointee, debug, default, from, hash, and generic support.

## Integration Points
This module is the adapter layer between the macro expansion registry and individual builtin derive implementations. It also centralizes span hygiene for builtin derives.

## Risks
Statement wrapping must preserve item spans and generated item categories. Def-site span centralization masks some derive implementations that do not set contexts themselves. Intrinsic helper paths must stay aligned with `core::intrinsics` names.

## Test/Build Signals
Signals come from all builtin derive tests, especially derives on item statements, generated intrinsic calls for enum comparisons/unreachable arms, and assertion-bound statements emitted by `Clone` and `Eq`.
