# Research: sources/rust-clippy/clippy_lints/src/macro_metavars_in_unsafe.rs

## Purpose
Implements `MACRO_METAVARS_IN_UNSAFE`, a suspicious lint that detects macro-expanded expression metavariables used only inside user-provided unsafe blocks. The goal is to avoid macros hiding unsafe obligations from call sites.

## Important APIs/Data Structures
The pass is `ExprMetavarsInUnsafe`, configured by `Conf::warn_unsafe_macro_metavars_in_private_macros`. `MetavarState` records whether a metavariable span was referenced in unsafe blocks or also in safe context. `BodyVisitor` tracks macro expansion depth and a stack of unsafe block `HirId`s. A `BTreeMap<Span, MetavarState>` accumulates cross-body expansion state.

## Control Flow
`check_body` skips bodies where the lint is allowed, then runs `BodyVisitor`. The visitor increments expansion depth on expanded statements and treats root-context expressions within expansion depth as metavariable expansions. Unsafe macro blocks are pushed only when they are user-provided, originate from a macro syntax context, and pass public/private macro filtering. `check_crate_post` collects unsafe blocks whose metavariables were never seen in safe context, fulfills `#[expect]` instances, deduplicates by root-context span, and emits diagnostics.

## Dependencies
Uses Rust HIR visitor APIs, `SyntaxContext`, lint-level queries, visibility and macro export checks, and `clippy_utils::is_lint_allowed`. `itertools::Itertools::dedup_by` deduplicates diagnostics.

## Integration Points
Registered as a late lint pass and driven at body and crate-post phases. It integrates with Clippy configuration and Rust lint expectation handling.

## Risks
Because Clippy sees macro expansions rather than definitions, unused macros are false negatives. Span identity and expansion-depth tracking are subtle; over-deduplication could miss distinct unsafe blocks, while under-filtering private macros can create noise.

## Test/Build Signals
Build coverage should include macro expansion, public/private macro configuration, repeated metavariables, safe-context suppression, and `#[expect]` fulfillment. No standalone tests are defined in this file.
