# Research: sources/rust/compiler/rustc_attr_parsing/src/attributes/util.rs

## Purpose
This file provides small shared helpers for built-in attribute parsers. It covers Rust version literal parsing, built-in attribute recognition, integer argument extraction, and limit parsing for attributes such as recursion or type length limits.

## Important APIs/Data Structures
- `parse_version(Symbol) -> Option<RustcVersion>` parses `major.minor[.patch]` string symbols and rejects suffixes such as `-dev`.
- `is_builtin_attr(&ast::Attribute) -> bool` treats doc comments and names known to `rustc_feature::is_builtin_attr_name` as built-in.
- `parse_single_integer(&mut AcceptContext, &ArgParser) -> Option<u128>` extracts a single integer literal from an attribute list.
- `AcceptContext::parse_limit_int(&NameValueParser) -> Option<Limit>` parses a string literal into `rustc_hir::limit::Limit` with targeted diagnostics.

## Control Flow
`parse_version` splits once on `-`, rejects additional suffix components, then parses dot-separated numeric components with a default patch of zero. `parse_single_integer` delegates list shape checking to `AcceptContext`, validates that the sole argument is a literal, then narrows it to `LitKind::Int`. `parse_limit_int` first requires a string literal, then maps `usize` parsing failures to human-readable `LimitInvalid` diagnostics.

## Dependencies
The helpers depend on AST literal types from `rustc_ast`, version and limit types from `rustc_hir`, built-in attribute knowledge from `rustc_feature`, and parser/context wrappers from this crate.

## Integration Points
Attribute-specific parsers call these helpers rather than duplicating common validation. `parse_limit_int` is implemented directly on `AcceptContext`, so it integrates with the central attribute diagnostic pipeline and uses the current attribute span and value span.

## Risks
The version parser intentionally rejects suffixes; using it where release-channel suffixes are expected would reject valid input. `parse_single_integer` accepts any integer literal width and returns `u128`, so callers must enforce smaller semantic ranges themselves. `parse_limit_int` panics on `IntErrorKind` variants that should be impossible under `usize` parsing assumptions.

## Test/Build Signals
Build coverage comes from compiling this crate and downstream attribute parsers that use the helpers. Useful behavioral tests are compiler UI tests for malformed numeric attributes, invalid limits, and stability version strings.
