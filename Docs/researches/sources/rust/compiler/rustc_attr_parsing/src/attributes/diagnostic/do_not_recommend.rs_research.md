# Research: sources/rust/compiler/rustc_attr_parsing/src/attributes/diagnostic/do_not_recommend.rs

## Purpose
Parses `#[diagnostic::do_not_recommend]`, which suppresses recommendation of selected trait impls in diagnostics.

## Important APIs/data structures
`DoNotRecommendParser` implements `SingleAttributeParser`. It accepts path `[diagnostic, do_not_recommend]`, warns on duplicates, allows all syntactic targets, and emits `AttributeKind::DoNotRecommend`.

## Control flow
`convert` first lints if any arguments are supplied. It then checks `cx.target`; only trait impl targets (`Target::Impl { of_trait: true }`) produce the semantic attribute. Other targets emit `MISPLACED_DIAGNOSTIC_ATTRIBUTES` with `IncorrectDoNotRecommendLocation` and return `None`.

## Dependencies
Uses `AcceptContext`, `ArgParser`, `Target`, lint categories `MALFORMED_DIAGNOSTIC_ATTRIBUTES` and `MISPLACED_DIAGNOSTIC_ATTRIBUTES`, and shared duplicate handling from `OnDuplicate`.

## Integration points
Registered through the central parser table as a single diagnostic attribute parser. Later trait selection and diagnostic rendering can inspect the resulting `AttributeKind`.

## Risks
The file intentionally accepts all targets at the target-checking layer and performs semantic placement locally; changes in `Target::Impl` shape could silently alter enforcement.

## Test/build signals
Test word form, rejected argument forms, valid trait impl placement, non-trait impl/noop linting, and duplicate warning behavior.
