# Research: sources/rustfmt/src/skip.rs

## Purpose
This file manages rustfmt skip configuration derived from attributes, especially `#[rustfmt::skip::macros(...)]` and `#[rustfmt::skip::attributes(...)]`.

## Important APIs/Data Structures
`SkipContext` groups macro and attribute skip-name contexts. `SkipNameContext` is either `All` or a `HashSet<String>` of skipped names. `is_skip_attr` recognizes rustfmt skip attribute paths. `get_skip_names` extracts names from attribute meta item lists.

## Control Flow
`SkipContext::update_with_attrs` extracts macro and attribute skip names from AST attributes and extends the current contexts. `SkipNameContext::update` merges another context, with `All` dominating specific values. `skip` checks whether a name should be skipped.

## Dependencies
It depends on rustc AST attributes and `rustc_ast_pretty::pprust` to stringify paths/segments.

## Integration Points
`RewriteContext` carries a `SkipContext`, and item/macro/attribute formatters consult it when deciding whether to rewrite specific constructs. `modules.rs` separately uses skip attributes to avoid resolving skipped modules.

## Risks
Path recognition uses stringified paths rather than semantic resolution. `get_skip_names` only extracts identifiers from meta item lists, so unusual literal or path forms are ignored. `All` state is irreversible within a merged context.

## Test/Build Signals
No unit tests are embedded. Useful signals include attributes for macros vs attributes, `skip_all`, context merging, malformed skip attributes, and interactions with regular `#[rustfmt::skip]`.
