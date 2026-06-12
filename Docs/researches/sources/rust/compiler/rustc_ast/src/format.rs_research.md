# Research: sources/rust/compiler/rustc_ast/src/format.rs

## Purpose

`format.rs` defines the parsed AST representation for `format_args!()` input: the template string pieces, argument list, placeholders, formatting trait, and formatting options.

## Important APIs and Data Structures

- `FormatArgs` is the root AST for one parsed format macro invocation, including span, template pieces, arguments, uncooked literal, and source-literal flag.
- `FormatArgsPiece` is either a literal symbol or a `FormatPlaceholder`.
- `FormatArguments` stores all arguments, counts unnamed and explicit arguments, and indexes names in an `FxHashMap`.
- `FormatArgument` pairs a `FormatArgumentKind` with an expression.
- `FormatArgumentKind` distinguishes normal positional, named, and captured arguments.
- `FormatPlaceholder` points at an argument and stores placeholder span, trait, and options.
- `FormatArgPosition` and `FormatArgPositionKind` model implicit, numeric, and named references.
- `FormatTrait`, `FormatOptions`, `FormatSign`, `FormatDebugHex`, `FormatAlignment`, and `FormatCount` model formatting details.

## Control Flow

`FormatArguments::add` appends a parsed argument, records named/captured identifiers, counts unnamed arguments only before named arguments, and asserts that captured arguments are appended after all explicit arguments. Lookup methods provide name, explicit index, unnamed slice, named slice, explicit slice, all-argument slice, and mutable all-argument access. `FormatArgumentKind::ident` returns the identifier carried by named or captured arguments.

## Dependencies

The file depends on `FxHashMap`, derive macros from `rustc_macros`, `Ident`, `Span`, and `Symbol` from `rustc_span`, AST `Expr`, and token literal kind `LitKind`.

## Integration Points

The parser for format macros constructs these structures. AST walking, diagnostics, linting, and lowering use the explicit/captured argument split, placeholder spans, and raw source-literal flag to produce accurate suggestions and semantic lowering.

## Risks

`FormatArguments::add` encodes ordering invariants and will panic if captured arguments are inserted before explicit ones are complete. `by_index` deliberately exposes only explicit arguments, so callers needing captured arguments must use `all_args`. The raw format literal may not originate from source for `concat!` or `include_str!`, and suggestions must respect `is_source_literal`.

## Test and Build Signals

Format macro parser tests, diagnostics for invalid placeholders, lints over format strings, and lowering tests for named/captured arguments are key signals. Derive-based walking and encoding checks catch structural incompatibilities during build.
