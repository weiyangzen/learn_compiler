# Research: sources/rust/compiler/rustc_builtin_macros/src/source_util.rs

## Purpose
This file implements built-in macros related to source locations, token/string conversion, module paths, and source-file inclusion: `line!`, `column!`, `file!`, `stringify!`, `module_path!`, `include!`, `include_str!`, and `include_bytes!`.

## Important APIs/data structures
Entry points are `expand_line`, `expand_column`, `expand_file`, `expand_stringify`, `expand_mod`, `expand_include`, `expand_include_str`, and `expand_include_bytes`. `load_binary_file` centralizes include file loading and dependency tracking. `find_path_suggestion` heuristically finds alternate relative paths for include read errors. `ExpandInclude` implements `MacResult` so `include!` can produce either an expression or items.

## Control flow
Location macros validate zero arguments and inspect `cx.expansion_cause()` and the source map. `stringify!` pretty-prints input tokens without expanding them. `include!` parses one string argument, resolves the path, adjusts module directory ownership while expanding included contents, and later parses the included file as either an expression or a sequence of items. `include_str!` and `include_bytes!` resolve and load files through `load_binary_file`, then emit string or included-byte AST expressions.

## Dependencies
The module depends on rustc source maps, parser construction from files, `rustc_expand::base::resolve_path`, `rustc_parse` file parsing/UTF-8 diagnostics, session file dependency tracking, and helpers from `crate::util`. Diagnostics come from `crate::errors` plus direct structured span errors.

## Integration points
`lib.rs` registers all macro entry points. `include!` integrates with module resolution by temporarily changing `current_expansion.module` and `dir_ownership` so nested `mod` declarations are resolved relative to the included file. `load_binary_file` updates `sess.file_depinfo` so included files participate in rebuild tracking.

## Risks
File path resolution, path remapping, and source-map dependency tracking are correctness-sensitive for reproducible builds and incremental compilation. `include!` must parse correctly in both item and expression positions and lint incomplete expression includes. Suggestions for missing files must avoid misleading paths.

## Test/build signals
Relevant signals are UI tests for location macros, path remapping, include parsing, invalid argument counts, invalid UTF-8 for `include_str!`, missing file suggestions, and dependency tracking behavior. Crate compilation validates the parser and AST APIs used by generated results.
