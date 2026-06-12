# Research: sources/rust/compiler/rustc_attr_parsing/src/attributes/lint_helpers.rs

## Purpose
Defines small no-argument marker attributes used by lints and internal analyses.

## Important APIs/data structures
Parsers include `RustcAsPtrParser`, `RustcPubTransparentParser`, `RustcPassByValueParser`, `RustcShouldNotBeCalledOnConstItemsParser`, and `AutomaticallyDerivedParser`. All implement `NoArgsAttributeParser` and create direct `AttributeKind` marker variants.

## Control flow
The shared `WithoutArgs` adapter validates word/no-argument form, handles duplicates according to default policy, and calls each parser's `CREATE` function.

## Dependencies
Uses the parser prelude for `AttributeKind`, target policies, and span handling.

## Integration points
These markers are attached to HIR attributes and later read by lint passes or derive-related logic.

## Risks
Most behavior is encoded in allowed target lists and downstream interpretation, so incorrect placement policies can create confusing lints without local parser failures.

## Test/build signals
Confirm each marker accepts no arguments, rejects arguments through shared diagnostics, returns the expected `AttributeKind`, and enforces/warns on intended targets.
