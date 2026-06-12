# Research: sources/rust/src/tools/clippy/clippy_lints/src/default.rs

## Purpose
This module implements two default-related style lints: `DEFAULT_TRAIT_ACCESS`, which prefers `Type::default()` over bare `Default::default()`, and `FIELD_REASSIGN_WITH_DEFAULT`, which prefers struct update initialization over immediate field reassignment after default construction.

## Important APIs/Data Structures
`Default` is a `LateLintPass` storing `reassigned_linted: FxHashSet<Span>` to suppress duplicate diagnostics. Helpers include `field_reassigned_by_stmt` for matching `binding.field = rhs` statements and `is_update_syntax_base` for ignoring `Foo { ..Default::default() }` bases.

## Control Flow
`check_expr` matches zero-argument calls resolving to the diagnostic item `default_fn`, filters derived/proc-macro/update-syntax cases, verifies the result is an ADT, and suggests the concrete ADT path. `check_block` scans each statement in a block for `let mut name = Default::default()` on accessible structs, then consumes consecutive following field assignments, rejects assignments that reference the original binding or cross syntax contexts, and emits a note suggesting a struct literal with `..Default::default()` when needed.

## Dependencies
The implementation relies on HIR matching, type checking, `clippy_utils` default detection, copy/drop analysis, source snippets, accessibility checks, and rustc diagnostic items.

## Integration Points
The pass is registered through `impl_lint_pass!` and its metadata appears in `declared_lints.rs`. It integrates with Clippy suggestion machinery and with rustc type information for ADT fields and generics.

## Risks
The block scan is intentionally local and consecutive-only, so it may miss assignments through aliases, tuple patterns, branches, or later non-consecutive writes. Suggestions are conservative around non-exhaustive fields, inaccessible fields, drops, generics, macros, and references to the defaulted binding.

## Test/Build Signals
Useful tests exercise direct `Default::default()` calls, fully-qualified default calls that should not lint, field reassignment on generic structs, non-exhaustive or private fields, macro expansions, and cases where `Drop` or non-`Copy` fields make the rewrite risky.
