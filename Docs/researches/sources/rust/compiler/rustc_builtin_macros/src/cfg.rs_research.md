# Research: sources/rust/compiler/rustc_builtin_macros/src/cfg.rs

## Purpose
Implements the `cfg!` macro, expanding a cfg predicate into a literal boolean representing whether it matches the current compilation configuration.

## Important APIs/Data Structures
- `expand_cfg` is the macro entry point.
- `parse_cfg` parses a single `CfgEntry` from macro tokens.
- Uses `MetaItemOrLitParser`, `AttributeParser::parse_single_args`, `parse_cfg_entry`, and `CFG_TEMPLATE` for cfg grammar validation.

## Control flow
`expand_cfg` applies definition-site context, parses the input, evaluates the resulting cfg entry with `attr::eval_config_entry`, and returns `cx.expr_bool`. Parse errors produce a dummy expansion. `parse_cfg` rejects empty input, parses one meta item or literal with recovery enabled, feeds it through the attribute parser as if it were `cfg(...)`, permits a trailing comma, and rejects extra tokens.

## Dependencies
Uses `rustc_attr_parsing`, `rustc_hir::attrs::CfgEntry`, `rustc_expand`, `rustc_parse`, `rustc_span`, and local cfg diagnostics in `errors`.

## Integration points
This is the builtin macro form of the same cfg language used by `#[cfg]` attributes. It shares parsing, lint node, feature, and session configuration with rustc attribute handling.

## Risks
The macro must accept exactly one predicate while keeping recovery diagnostics useful. Divergence between `cfg!` parsing and attribute cfg parsing would be user-visible. Span context affects where generated boolean literals and diagnostics point.

## Test/build signals
Relevant tests cover `cfg!()` empty input, multiple predicates, trailing commas, malformed cfg syntax, feature-gated cfg forms, and true/false evaluation under target/session cfg flags.
