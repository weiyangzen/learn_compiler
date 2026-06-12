# Research: sources/rust/src/tools/clippy/clippy_lints/src/unnecessary_wraps.rs

## Purpose
This lint detects non-closure functions that return `Option` or `Result` but every return expression wraps a value in `Some` or `Ok`, making the wrapper unnecessary.

## Important APIs/Data Structures
The pass is `UnnecessaryWraps { avoid_breaking_exported_api }`. It uses `return_ty`, `find_all_ret_expressions`, `contains_return`, and language items `OptionSome` and `ResultOk`.

## Control Flow
`check_fn` skips closures, exported APIs when configured, trait impl methods, and trait methods. It resolves the actual return type to `Option<T>` or `Result<T, E>`, then walks all return expressions and accepts only direct constructor calls to `Some(arg)` or `Ok(arg)` without nested return expressions. If all returns match, it suggests changing the return type and removing wrappers from return expressions.

## Dependencies
It depends on Clippy config, effective visibility, HIR parent nodes, return type utilities, return-expression visitors, source snippets, lang items, and diagnostics.

## Integration Points
This standalone `LateLintPass` complements type/API simplification lints. It respects `avoid_breaking_exported_api` because changing a return type is a breaking API change.

## Risks
The lint can be a false positive when signatures intentionally satisfy external conventions. Suggestions are maybe incorrect because callers and control flow may require broader edits; unit inner types are handled specially but still need care.

## Test/Build Signals
Tests should cover private/public functions, methods, trait impls skipped, trait declarations skipped, all `Some`, all `Ok`, mixed `None`/`Err`, nested returns inside constructor args, unit inner types, and macro spans. Build risk is moderate around return visitor utilities.
