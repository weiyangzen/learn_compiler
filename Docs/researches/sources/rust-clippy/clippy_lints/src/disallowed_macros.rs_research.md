# Research: sources/rust-clippy/clippy_lints/src/disallowed_macros.rs

## Purpose
Implements configurable `DISALLOWED_MACROS`, warning on macro expansions named in `clippy.toml`, including derive and attribute macro cases.

## Important APIs/Data Structures
`DisallowedMacros` stores a macro `DefIdMap`, a `seen: FxHashSet<ExpnId>` for deduplication, an optional `derive_src: OwnerId`, and an `AttrStorage` cache from the early pass. `check` walks `macro_backtrace(span)`.

## Control Flow
Late hooks feed spans from crate, expressions, statements, types, patterns, items, visibility spans, impl items, trait items, and paths into `check`. For each macro in the backtrace, the pass suppresses duplicate expansion IDs, checks the configured map, and emits either a normal span lint or a HIR-level derive lint tied to the item that owns the derive attribute.

## Dependencies
Depends on `clippy_config`, `create_disallowed_map`, `clippy_utils::macros::macro_backtrace`, rustc macro expansion metadata, and `crate::utils::attr_collector::AttrStorage`.

## Integration Points
This late pass consumes macro spans cached by an earlier attribute collector. It also tracks the latest struct/enum/union item so derive macro lint levels are applied to the source item rather than generated code.

## Risks
Span coverage is broad and duplicate filtering is expansion-ID based; missing a hook may miss a macro use, while over-broad spans can report macro parents rather than the intended call.

## Test/Build Signals
UI tests should include function-like macros, derives, attribute macros, visibility spans, binary operator spans from macro expansion, reasons, allow levels, and duplicate expansion suppression.
