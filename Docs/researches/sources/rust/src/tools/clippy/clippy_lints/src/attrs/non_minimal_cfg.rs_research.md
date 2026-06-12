# Research: sources/rust/src/tools/clippy/clippy_lints/src/attrs/non_minimal_cfg.rs

## Purpose
This helper implements `NON_MINIMAL_CFG`, warning on redundant nested `cfg(any(...))` or `cfg(all(...))` structures.

## Important APIs/Data Structures
`check(cx, attr)` starts from `cfg` attributes. `check_nested_cfg(cx, items)` recursively examines `MetaItemInner` lists.

## Control Flow
For each nested `any` or `all`, the helper recursively checks children. It reports a single-condition nested `any/all` and suggests replacing it with the child condition when source text is available. It also reports empty `all()` as unneeded.

## Dependencies
It depends on parent constants, Clippy diagnostics, source text extraction, rustc AST meta item types, early lint context, symbols, and applicability.

## Integration Points
`EarlyAttributes::check_attribute` calls it for each attribute before post-expansion checks.

## Risks
Suggestions are maybe incorrect because cfg expression formatting and macro contexts can be tricky. The helper only handles `cfg`, not arbitrary cfg-like constructs outside attributes.

## Test/Build Signals
Tests should cover nested single-condition `any/all`, empty `all`, multiple-condition cases, recursion, and unavailable source text.
