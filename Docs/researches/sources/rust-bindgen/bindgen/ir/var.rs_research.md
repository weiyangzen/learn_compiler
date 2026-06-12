# Research: sources/rust-bindgen/bindgen/ir/var.rs

## Purpose

This file defines bindgen's IR for variables and constants, including C/C++ `VarDecl` items and macro constants. It parses macro definitions, evaluates constant values, selects Rust integer/float/string representations, handles function-like macro callbacks, and records variable metadata such as names, mangling, link names, type IDs, values, and const qualification.

## Important APIs and Data Structures

- `VarType` represents constant values as `Bool`, `Int(i64)`, `Float(f64)`, `Char(u8)`, or raw byte `String(Vec<u8>)`.
- `Var` stores `name`, optional `mangled_name`, optional `link_name`, `ty: TypeId`, optional `val: VarType`, and `is_const`.
- `Var::new` validates non-empty names and constructs the IR node.
- Accessors expose constness, value, type ID, user-visible name, mangled name, and link name.
- `DotAttributes for Var` emits const and mangled-name rows for graph output.
- `default_macro_constant_type` chooses an `IntKind` for integer macro values based on sign, `default_macro_constant_type`, and `fit_macro_constants`.
- `handle_function_macro` extracts the macro signature and body tokens for parse callbacks.
- `ClangSubItemParser for Var` parses `CXCursor_MacroDefinition` and `CXCursor_VarDecl`.
- `parse_macro`, `parse_macro_clang_fallback`, `parse_int_literal_tokens`, and `get_integer_literal_from_cursor` implement macro and literal evaluation helpers.
- `duplicated_macro_diagnostic` emits duplicate macro warnings, with optional experimental diagnostics.

## Control Flow

For macro definitions, the parser first gives every parse callback a chance to ignore the macro. Function-like macros are split at the closing parenthesis and forwarded to `func_macro`, then skipped as normal constants. Object-like macros are evaluated through `parse_macro`; failed or invalid evaluations are skipped. The context records every parsed macro value before duplicate handling so later derived macros can still resolve prior definitions. Valid results are converted to `TypeKind` and `VarType`, with callbacks able to customize integer macro types and observe string macros.

For `VarDecl`, the parser starts from the Clang spelling, applies generated-name override callbacks only for external linkage, rejects empty names, and resolves optional link-name overrides. It determines constness from the Clang type or const array element type, converts the Clang type to a bindgen `TypeId`, and then tries to evaluate a literal value from the canonical type. Integer values use Clang evaluation and then token fallback; floats and strings use Clang evaluation. Finally, it records cursor mangling and returns a new `Var`.

Macro fallback parsing, when enabled, reuses a fallback translation unit with precompiled headers, reparses an artificial `int main() { MACRO; }`, walks to the expression cursor, evaluates it as an integer, and returns the macro name and value.

## Dependencies

The file depends on codegen macro type settings, IR context/type/item helpers, `DotAttributes`, `cursor_mangling`, `IntKind`, `TypeKind`/`FloatKind`, parse callbacks, Clang wrappers and tokens, `ClangSubItemParser`, `ParseError`, `ParseResult`, `cexpr` expression/literal evaluation, raw `clang_sys` cursor/linkage/type constants, `std::io`, and `std::num::Wrapping`.

## Integration Points

`Var` nodes feed codegen for constants, static variables, string macros, and generated link names. Macro parsing integrates with `ParseCallbacks` through `will_parse_macro`, `modify_macro`, `func_macro`, `str_macro`, `int_macro`, name override, and link-name override hooks. Parsed macros are stored in `BindgenContext` so later macro expressions can reference earlier values.

The variable parser uses `Item::builtin_type` and `Item::from_ty` to connect variables to the type graph. Duplicate macro diagnostics and fallback translation units connect this file to optional diagnostics and Clang fallback infrastructure.

## Risks

- Macro parsing is order-sensitive because it depends on previously parsed macro definitions in the context.
- Duplicate macro handling logs a warning even though `#undef` is ignored, so benign redefine patterns can look suspicious.
- `handle_function_macro` only reports function-like macros when it can locate a closing parenthesis and decode the left side as UTF-8.
- Character macro parsing assumes single-byte characters for `CChar::Char` and unwraps raw values into `u8`.
- Clang fallback currently returns only integer results and depends on AST shape assumptions for the artificial `main`.
- `VarDecl` literal extraction is limited; comments explicitly note weaker handling for `char` and strings.
- Several branches assume Clang identifiers and token spellings are valid UTF-8 after earlier enforcement.

## Test and Build Signals

No unit tests live in this file. Practical coverage comes from macro, constant, static variable, duplicate macro, parse callback, and string macro tests in the wider bindgen suite. Build signals include successful compilation with and without `experimental` diagnostics and successful linking with `cexpr`, `clang_sys`, and Clang fallback support. Targeted tests should exercise signed/unsigned macro type fitting, function-like macro callbacks, fallback macro parsing, external variable name/link overrides, and const array value behavior.
