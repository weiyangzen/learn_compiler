# Research: sources/rust/src/tools/rust-analyzer/crates/hir-expand/src/builtin/fn_macro.rs

## Purpose
This file implements builtin function-like macro expansion. It separates lazily expanded builtins such as `line!`, `assert!`, `cfg!`, `format_args!`, and panic-related macros from eagerly expanded builtins such as `concat!`, `include!`, `env!`, and `compile_error!`.

## Important APIs/Data Structures
- `register_builtin!` declares `BuiltinFnLikeExpander`, `EagerExpander`, dispatch tables, and name lookup.
- `BuiltinFnLikeExpander::expand` and `EagerExpander::expand` apply def-site hygiene to the call span before invoking the registered expander.
- Classification helpers include `BuiltinFnLikeExpander::is_asm`, `EagerExpander::is_include`, `is_include_like`, and `is_env_or_option_env`.
- `find_builtin_macro` maps a macro name to either a lazy builtin or eager expander.
- `include_input_to_file_id` parses an include path and resolves it to an `EditionedFileId`.
- Utility functions include `parse_string`, `relative_file`, `get_env_inner`, `unescape_str`, `mk_pound`, and helpers for byte concatenation.

## Control Flow
Lookup returns `Either::Left` for normal builtin macros and `Either::Right` for eager macros. Normal expansion usually synthesizes a token tree directly: simple dummies for `line!`, `column!`, `file!`, and `module_path!`; wrappers for `format_args!` and asm macros; panic/unreachable calls selected by edition; and `cfg!`/`cfg_select!` results based on crate cfg options. Eager macro expansion parses already-expanded inputs: `concat!` and `concat_bytes!` fold literal tokens, `include!` resolves a file and converts its parsed syntax to token trees, `include_str!` reads file text when available, and `env!`/`option_env!` consult crate environment data.

## Dependencies
The file depends on `base_db::AnchoredPath`, `cfg::CfgExpr`, interned symbols, `mbe::expect_fragment`, `span` file/span types, `syntax` unescape helpers, `syntax_bridge`, local hygiene helpers, `ExpandDatabase`, `MacroCallId`, `ExpandResult`, `ExpandError`, and local token-tree APIs. File resolution goes through `ExpandDatabase::resolve_path`, `file_text`, crate data, and cfg/env queries.

## Integration Points
`builtin.rs` re-exports the expander types, lookup function, and include helper. `db.rs` dispatches `MacroDefKind::BuiltIn` and `BuiltInEager` through these expanders. `eager.rs` constructs macro calls that contain pre-expanded eager arguments. `include!` integrates directly with the HIR file model by returning an `EditionedFileId` parsed through the database.

## Risks
Several builtins are intentionally approximate for IDE use: `line!`, `column!`, `file!`, `module_path!`, `include_bytes!`, and unresolved environment variables return dummy values. This helps type checking but can differ from rustc output. `concat!` and `concat_bytes!` perform hand-rolled token validation and literal unescaping, so malformed or edge-case literals require careful diagnostics. Include resolution must avoid recursive inclusion except where explicitly allowed. Edition-sensitive panic selection relies on expansion context traversal and may be incomplete around `allow_internal_unstable`.

## Test/Build Signals
There are no local tests. Useful validation comes from builtin macro expansion tests for `assert!`, `cfg!`, `cfg_select!`, `concat!`, `concat_bytes!`, `include!`, `include_str!`, and env macros, plus build checks that quote syntax and token-tree APIs remain compatible.
