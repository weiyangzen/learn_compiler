# Research: sources/rust-clippy/clippy_lints/src/min_ident_chars.rs

## Purpose
Implements the `MIN_IDENT_CHARS` restriction lint, which reports identifiers whose textual length is less than or equal to the configured threshold unless explicitly allowed. It is intentionally noisy and focuses on readability by discouraging single-character or otherwise short names.

## Important APIs/Data Structures
The main lint pass is `MinIdentChars`, carrying `allowed_idents_below_min_chars: FxHashSet<String>` and `min_ident_chars_threshold: u64` from `Conf`. `IdentVisitor` walks HIR item and trait item IDs because not every identifier is reached through `check_pat`. Helper functions include `is_ident_too_short`, `emit_min_ident_chars`, `opt_as_use_node`, `is_not_in_trait_impl`, and `get_param_name`.

## Control Flow
`check_item` and `check_trait_item` skip work when the threshold is zero, then walk HIR with `IdentVisitor`. Trait declarations also explicitly inspect function argument identifiers because pattern callbacks may not run for declarations. `check_pat` catches binding patterns, suppressing trait-impl parameters whose names match the trait declaration. `IdentVisitor::visit_id` resolves the HIR node safely, extracts an ident, applies exclusions for trait refs, unaliased imports, generic parameter uses, primitive/external paths, and proc-macro generated identifiers, then emits the lint.

## Dependencies
This file depends on rustc HIR nodes and parent iteration, `rustc_span` identifier metadata, Clippy configuration, `clippy_utils::is_from_proc_macro`, and diagnostic emission through `span_lint`.

## Integration Points
The pass is registered by `impl_lint_pass!(MinIdentChars => [MIN_IDENT_CHARS])` and is constructed from Clippy configuration. It integrates with trait implementation metadata to avoid warning on trait-mandated names and with import resolution to avoid warning on names users cannot reasonably control.

## Risks
Identifier length is byte-length based through `str.len()`, so non-ASCII identifiers may not match user expectations. The HIR lookup workaround around owner nodes is sensitive to rustc HIR internals. False positives are controlled by many exclusions, but changes in import, trait, or proc-macro representation could alter behavior.

## Test/Build Signals
Useful signals include UI tests for allowed identifiers, zero threshold, trait method parameter matching, aliased and unaliased imports, generic type/const parameters, external macros, proc macros, and short binding patterns. Build failures would likely surface as rustc HIR API drift around owner nodes or trait item metadata.
