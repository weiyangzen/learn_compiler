# Research: sources/rust/compiler/rustc_attr_parsing/src/attributes/cfg_select.rs

## Purpose
This file parses the `cfg_select` macro branch grammar into reachable, wildcard, and unreachable branch collections, and emits lints for branches that can never be selected.

## Important APIs and Data Structures
`CfgSelectPredicate` is either a parsed `CfgEntry` or a wildcard underscore token. `CfgSelectBranches` stores `reachable` cfg branches, the first `wildcard`, and post-wildcard `unreachable` branches. `pop_first_match` removes the first branch whose cfg satisfies a predicate or falls back to the wildcard. `into_iter_tts` consumes all stored branch token streams. `parse_cfg_select` is the main parser.

## Control Flow
`parse_cfg_select` loops until EOF. It rejects branch outer attributes, parses either `_ => <delimited token tree>` or `<cfg predicate> => <delimited token tree>`, sends cfg predicates through `AttributeParser::parse_single_args` with `parse_cfg_entry`, and classifies branches after the first wildcard as unreachable. After parsing, it reports any branch-attribute error and calls `lint_unreachable`. The lint pass tracks simple known boolean cfg-name facts and wildcard reachability to buffer `UNREACHABLE_CFG_SELECT_PREDICATES` lints.

## Dependencies
The file depends on `rustc_parse::Parser`, token and token stream types, `rustc_feature::Features`, `rustc_session::Session`, cfg entries from HIR attrs, lint definitions, local `AttributeParser`, `parse_cfg_entry`, parser helpers, and local errors.

## Integration Points
The macro expansion path for `cfg_select` consumes `CfgSelectBranches` and calls `pop_first_match` to select branch token streams. This file integrates with the same cfg parser used by `#[cfg]`, sharing feature gating and diagnostics via `parse_cfg_entry`.

## Risks
The unreachable analysis is intentionally shallow; it handles booleans and simple name/not-name facts but not arbitrary `all`, `any`, values, or versions. Branch outer attributes are parsed only to reject them, so recovery must avoid consuming branch syntax incorrectly. Wildcard handling is order-sensitive because only the first wildcard is selectable.

## Test/Build Signals
Tests should cover branch parsing, wildcard fallback, multiple wildcards, branches after wildcard, outer attributes/doc comments on branches, simple unreachable cfg-name combinations, and preservation of all token streams through `into_iter_tts`.
