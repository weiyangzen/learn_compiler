# Research: sources/rust-clippy/clippy_lints/src/unit_types/unit_arg.rs

## Purpose
Implements `UNIT_ARG`, warning when non-literal unit expressions are passed as call or method arguments.

## Important APIs/Data Structures
`check` is the entry point; helpers include `lint_unit_args`, `is_questionmark_desugar_marked_call`, snippet extraction, `MaybeTypeUncertain`, and `fmt_stmts_and_call`.

## Control Flow
The check skips expansions and question-mark desugaring, collects unit-typed receiver/arguments that are not unit literals, paths, or try matches, then builds suggestions to remove trailing semicolons, replace empty/default expressions with `()`, or move side-effect expressions before the call.

## Dependencies
Uses HIR call forms, typeck results, source snippets, expression type certainty, indentation/reindent helpers, default/empty-block detection, and diagnostics.

## Integration Points
Called from `unit_types/mod.rs` during expression checks.

## Risks
Suggestions need to preserve side effects, evaluation order, and type inference. Macro expansions and uncertain expression types are intentionally guarded.

## Test/Build Signals
Test function and method arguments, receivers, blocks with trailing semicolons, default/empty blocks, uncertain types, parent expression contexts requiring wrapping blocks, try desugaring, and macros.
