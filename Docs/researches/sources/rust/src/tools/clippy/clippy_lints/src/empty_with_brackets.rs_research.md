# Research: sources/rust/src/tools/clippy/clippy_lints/src/empty_with_brackets.rs

## Purpose
This module implements `EMPTY_ENUM_VARIANTS_WITH_BRACKETS` and `EMPTY_STRUCTS_WITH_BRACKETS`, restriction lints that flag empty `()` or `{}` brackets on variants and structs when unit-style syntax could be used.

## Important APIs/Data Structures
`EmptyWithBrackets` stores `empty_tuple_enum_variants: FxIndexMap<LocalDefId, Usage>`. `Usage` records whether an empty tuple variant is unused, used as a function, or referenced before its definition was seen, plus redundant use-site spans.

## Control Flow
`check_item` immediately lints empty bracketed structs. `check_variant` records empty enum variants, skipping reachable tuple variants because removing parentheses changes public constructor API. `check_expr` and `check_pat` track use sites where empty tuple/struct variants are called or matched with redundant brackets. `check_crate_post` emits enum variant diagnostics after all uses are known, optionally suggesting removal at both the definition and redundant use sites.

## Dependencies
The lint depends on HIR item/variant/expression/pattern matching, ADT/constructor resolution, effective visibility, local `DefId`s, source span trimming, cfg detection, non-whitespace checks, and diagnostics.

## Integration Points
It integrates with public API safety rules: removing brackets creates or changes constants/constructors, so reachable tuple variants are excluded. It also coordinates definition and use-site analysis across the whole crate.

## Risks
The syntax change can be a breaking API change, so suggestions are conservative and often maybe-incorrect or hidden. Cfg-hidden fields, macro expansions, and constructor use before definition complicate tracking.

## Test/Build Signals
Tests should cover empty structs with braces/parentheses, enum variants with braces/parentheses, reachable public tuple variants, private variants with redundant call/pattern use sites, cfg-containing definitions, macro expansions, and constructor resolution for struct-like variants.
