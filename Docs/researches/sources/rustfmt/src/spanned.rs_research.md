# Research: sources/rustfmt/src/spanned.rs

## Purpose
This file centralizes span extraction for AST and rustfmt wrapper types, usually including outer attributes when those attributes should be formatted with the node.

## Important APIs/Data Structures
`Spanned` is a trait with `span() -> Span`. Macros implement attribute-aware span construction. Implementations cover boxed nodes, rustc `source_map::Spanned`, many AST items, statements, patterns, types, arms, params, generic constructs, macro args, meta item inners, precise capturing args, and `RangeOperand`.

## Control Flow
Most implementations return the node span expanded to the first outer attribute. Specialized implementations compute more accurate spans for statements, match arms, params, generic params, field definitions, function return types, generic args/bounds, and macro args.

## Dependencies
It depends on rustc AST/span types, `MacroArg`, `RangeOperand`, and utility helpers for span construction and outer attributes.

## Integration Points
List itemization, overflow formatting, pair formatting, and visitor code use `Spanned` to locate source fragments, comments, and delimiters.

## Risks
Incorrect span expansion can drop attributes, duplicate comments, or include too much source. Some implementations depend on AST invariants such as available bounds or default type spans. `FieldDef` contains a FIXME for default field values.

## Test/Build Signals
No local tests exist. Signals should include attributes on items/expressions/fields, macro statements with attrs, generic params with defaults, match arms without bodies, and range pattern endpoints.
