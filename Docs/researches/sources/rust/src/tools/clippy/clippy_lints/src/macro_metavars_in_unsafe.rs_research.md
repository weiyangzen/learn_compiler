# Research: sources/rust/src/tools/clippy/clippy_lints/src/macro_metavars_in_unsafe.rs

## Purpose
This file implements `MACRO_METAVARS_IN_UNSAFE`, warning when a macro expansion places expression metavariables inside user-provided `unsafe` blocks without also referencing them in a safe context.

## Important APIs/Data Structures
`ExprMetavarsInUnsafe` is the lint pass and stores configuration plus a `BTreeMap<Span, MetavarState>`. `MetavarState` distinguishes `ReferencedInUnsafe { unsafe_blocks }` from `ReferencedInSafe`. `BodyVisitor` tracks macro unsafe-block nesting and expansion depth.

## Control Flow
For each body, the visitor descends through statements and expressions. When it enters a user unsafe block from an eligible macro definition, it records the unsafe block and increments expansion depth. A root-context expression encountered while expansion depth is positive is treated as a metavariable expansion. Safe references override unsafe-only state; unsafe references accumulate unsafe block IDs. At crate end, the pass deduplicates unsafe block spans, fulfills relevant `expect` lint levels, and emits diagnostics for remaining unsafe-only metavariable blocks.

## Dependencies
It depends on `clippy_config::Conf`, macro expansion `SyntaxContext`, HIR visitors, visibility checks, lint-level APIs, `is_lint_allowed`, `find_attr`, and `itertools::dedup_by`.

## Integration Points
The pass is constructed with configuration controlling private macro warnings. It reports a lint declared in this file and runs across bodies plus `check_crate_post`, making it stateful across the whole crate.

## Risks
The lint works on expansions rather than macro definitions, so unused macros are false negatives. Span/deduplication behavior is subtle, especially with `#[expect]`, public macro detection, and root-context metavariable identification.

## Test/Build Signals
Tests should cover public/exported macros, private macro configuration, metavariables referenced both safely and unsafely, multiple unsafe blocks, macro invocations in several bodies, `#[expect]`, doc-hidden macros, and non-user unsafe sources.
