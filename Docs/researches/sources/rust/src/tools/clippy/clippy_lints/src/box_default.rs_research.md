# Research: sources/rust/src/tools/clippy/clippy_lints/src/box_default.rs

## Purpose
This file implements the `BOX_DEFAULT` Clippy lint. It detects `Box::new(Default::default())` and related default-equivalent constructions where `Box::default()` is shorter and equivalent.

## Important APIs/data structures
The lint is declared with `declare_clippy_lint!` and registered through `declare_lint_pass!(BoxDefault => [BOX_DEFAULT])`. `LateLintPass::check_expr` is the entry point. Helper functions include `is_plain_default`, `is_local_vec_expn`, and `given_type`; `InferVisitor` scans HIR types for inferred, opaque, or trait-object pieces that would make the rewrite less certain.

## Control flow
`check_expr` first matches a call expression shaped like `Box::new(arg)`, verifies the callee is the owned-box lang item and the argument is itself a call, then filters out external macro contexts. It accepts either a plain diagnostic `Default::default` call or a default-equivalent argument where the surrounding type is explicitly known. On success it emits a machine-applicable replacement of the whole expression with `Box::default()`.

## Dependencies
The file depends on rustc HIR nodes and visitors, lang items, `LateContext`, spans, and Clippy utilities for diagnostics, macro backtraces, default-equivalence checks, path matching, and expression signatures.

## Integration points
It is a standalone late lint pass over expressions. It integrates with Clippy's macro hygiene helpers to allow local `vec!` expansion cases while avoiding foreign macro rewrites.

## Risks
False positives are mainly controlled by requiring a real `Box::new`, default-equivalent argument, matching syntax contexts, and known target type. The main risk is suggestion quality around complex inferred types or macro-expanded code, which is why `given_type` and `InferVisitor` are conservative.

## Test/build signals
Relevant validation should cover `Box::new(Default::default())`, `T::default()` equivalents, explicit and inferred target types, `vec!` expansion behavior, and macro hygiene. Build signals come from successful Clippy lint-pass compilation and UI tests checking the exact suggestion.
