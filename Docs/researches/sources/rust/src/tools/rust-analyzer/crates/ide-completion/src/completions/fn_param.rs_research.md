# Research: sources/rust/src/tools/rust-analyzer/crates/ide-completion/src/completions/fn_param.rs

## Purpose
This module suggests function, method, closure, and local function parameters by reusing parameter names/types from nearby functions and visible locals.

## Important APIs/data structures
- `complete_fn_param` is the entry point from pattern completion contexts.
- `fill_fn_params` gathers candidate parameters for function contexts.
- `params_from_stmt_list_scope` gathers local names and HIR-displayed types for closure/local function contexts.
- `remove_duplicated`, `should_add_self_completions`, `comma_wrapper`, `is_simple_param`, and `param_qualifier` shape insertion behavior.

## Control flow
The entry point requires a parameter pattern context. It preserves existing `ref`/`mut` qualifiers, computes comma insertion/removal around the current parameter, and emits binding completions without custom lookup text. Function contexts scan surrounding source file, item lists, and assoc item lists for simple parameters, add visible locals for local functions, remove duplicates already present in the current parameter list, and optionally add `self`, `&self`, `mut self`, and `&mut self` in impl/trait first-parameter position. Closure contexts suggest visible locals when the current parameter is simple.

## Dependencies
It depends on syntax AST traversal and token navigation, HIR display for local types, `FxHashMap`, `itertools::Either`, completion pattern contexts, and completion item construction.

## Integration points
`completions.rs` calls this from `complete_patterns`, so parameter suggestions participate in name/pattern completion. It complements general pattern and record-pattern completions.

## Risks
The scan is intentionally syntax-local and simple-parameter-focused, so complex patterns suppress suggestions. Comma wrapping rewrites the whole current parameter range and depends on neighboring token classification. Suggestions omit lookup text by design due to known completion ranking issues.

## Test/build signals
No inline tests are present. Important tests should cover duplicate removal, qualifier preservation, comma insertion, self completions, closure local capture suggestions, local function scope, and complex-pattern suppression.
