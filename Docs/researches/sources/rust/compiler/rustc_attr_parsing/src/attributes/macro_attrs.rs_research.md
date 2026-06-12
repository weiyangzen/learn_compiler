# Research: sources/rust/compiler/rustc_attr_parsing/src/attributes/macro_attrs.rs

## Purpose
Parses declarative macro attributes such as `macro_use`, `macro_export`, `allow_internal_unsafe`, `collapse_debuginfo`, `macro_escape`, and `rustc_proc_macro_decls`.

## Important APIs/data structures
`MacroUseParser` is a stateful parser over `MacroUseArgs`, tracking `UseAll` vs specific imported macro names and spans for duplicate warnings. Other parsers are single/no-args wrappers producing `MacroEscape`, `AllowInternalUnsafe`, `MacroExport`, `CollapseDebugInfo`, and `RustcProcMacroDecls`.

## Control flow
`macro_use` without args switches to use-all and warns on previous specific imports; list form collects identifier arguments or warns if use-all was already seen. `macro_export` accepts no args or exactly `local_inner_macros`. `collapse_debuginfo` requires one of `yes`, `no`, or `external`.

## Dependencies
Uses `MacroUseArgs`, `CollapseMacroDebuginfo`, `INVALID_MACRO_EXPORT_ARGUMENTS`, shared parser prelude, and target policies.

## Integration points
Macro resolution/export, hygiene, and debug-info generation consume these `AttributeKind` variants.

## Risks
`MacroUseParser::finalize` returns `None` only if no span was seen; its internal state must stay consistent when switching from specific imports to use-all. Compatibility warning behavior for macro export arguments is intentionally lint-based.

## Test/build signals
Cover `macro_use` use-all/specific/duplicates/empty list, invalid macro-use literals, macro-export local-inner parsing, collapse-debuginfo choices, duplicate policies, and target restrictions.
