# Research: sources/rust/src/tools/clippy/clippy_lints/src/toplevel_ref_arg.rs

## Purpose
Implements `TOPLEVEL_REF_ARG`, warning on top-level `ref` bindings in function parameters and `let` statements.

## Important APIs/Data Structures
The pass inspects HIR patterns with `BindingMode(ByRef::Yes, ...)`. It uses `iter_input_pats` for function parameters and coordinates with the `REF_PATTERNS` lint to avoid duplicate reports.

## Control Flow
`check_fn` skips closures, iterates input patterns, and emits a parameter warning when `ref` appears directly on the whole argument pattern. `check_stmt` recognizes `let ref name = init` or `let ref mut name = init`, builds a replacement using `&init` or `&mut init`, preserves optional type annotations, and emits a machine-applicable suggestion when possible.

## Dependencies
Depends on Clippy lint-allowance checks, snippet/source helpers, `Sugg`, HIR function/statement callbacks, and macro-span filtering.

## Integration Points
Late lint integrated with `ref_patterns` by only emitting when that lint is allowed. It uses HIR ids in diagnostics so local allowances apply accurately.

## Risks
For function parameters, changing from `ref x: T` to `x: &T` changes the function signature and callers, so only a warning is emitted. Let suggestions can be affected by complex initializers or type snippets.

## Test/Build Signals
Tests should cover function params, closures suppression, `let ref`, `let ref mut`, typed lets, external macros, `REF_PATTERNS` allowance interactions, and destructuring patterns that are not top-level bindings.
