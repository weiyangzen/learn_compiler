# Research: sources/rust/compiler/rustc_attr_parsing/src/attributes/proc_macro_attrs.rs

## Purpose
Parses procedural macro declaration attributes: `proc_macro`, `proc_macro_attribute`, `proc_macro_derive`, and internal `rustc_builtin_macro`.

## Important APIs/data structures
No-args parsers produce `ProcMacro` and `ProcMacroAttribute`. `ProcMacroDeriveParser` and `RustcBuiltinMacroParser` use `parse_derive_like` to extract an optional/required macro name and helper attributes.

## Control flow
`parse_derive_like` expects list form, parses the first identifier as the derive/builtin name, optionally parses `attributes(...)`, validates raw-ident eligibility, lints helper names that collide with builtin attributes, and rejects trailing arguments. `rustc_builtin_macro` may omit the name entirely.

## Dependencies
Uses `AMBIGUOUS_DERIVE_HELPERS`, `rustc_feature::is_builtin_attr_name`, `ThinVec`, and common parser prelude.

## Integration points
Macro expansion and proc-macro registration consume the resulting `AttributeKind` variants.

## Risks
Helper attribute ambiguity is linted, not rejected. The parser must preserve compatibility for builtin macros with no trait name while requiring names for proc-macro derives.

## Test/build signals
Test all four attributes, derive helper lists, builtin helper collision lint, missing/extra arguments, raw identifier validation, and target warnings for crate/macro-call placements.
