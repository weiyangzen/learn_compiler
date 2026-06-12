# Research: sources/rust-clippy/clippy_lints/src/toplevel_ref_arg.rs

## Purpose
Implements the `TOPLEVEL_REF_ARG` style lint. It discourages `ref` on an entire function parameter or `let` pattern, because it can obscure ownership and is usually clearer as an explicit reference type or `&expr` initializer.

## Important APIs/Data Structures
`ToplevelRefArg` is a late lint. It uses `iter_input_pats` for function arguments, HIR `BindingMode(ByRef::Yes, _)`, `Sugg` for reference suggestions, and the `REF_PATTERNS` lint id to avoid duplicate reporting when that lint is active.

## Control Flow
`check_fn` skips closures, then reports top-level `ref` bindings in input patterns when `REF_PATTERNS` is allowed and the span is user code. `check_stmt` matches `let ref name = init` and constructs a replacement `let name[: &T] = &init;`, preserving mutability as `&mut` when needed.

## Dependencies
The lint depends on HIR function and let patterns, source snippets, suggestion formatting, lint-allow queries, and macro expansion checks.

## Integration Points
It coordinates with `crate::ref_patterns::REF_PATTERNS` so users do not get overlapping lint messages for the same pattern issue.

## Risks
Function-parameter diagnostics have no automatic suggestion because changing `fn foo(ref x: T)` to `fn foo(x: &T)` requires signature and call-site changes. Let-binding suggestions may be wrong if dereference use sites also need edits.

## Test/Build Signals
No inline tests are present. UI tests should cover function parameters, `let ref`, `let ref mut`, typed locals, macro exclusions, closure exclusion, and interaction with `ref_patterns` allow/deny state.
