# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/signature_help.rs

## Purpose

This file computes editor signature help at a cursor position. It renders callable parameters, generic parameters, record fields, tuple patterns, and tuple expressions, and identifies the active argument or field being edited.

## Important APIs/data structures

- `SignatureHelp` stores optional documentation, a rendered `signature`, the `active_parameter`, and ranges of each parameter label inside the signature string.
- `signature_help(db, FilePosition)` is the entry point.
- `signature_help_for_call` handles function calls, tuple structs, tuple enum variants, closures, function pointers, and `Fn*` impl calls.
- `signature_help_for_generics` renders generic parameter lists and default type/const parameters.
- `signature_help_for_record_lit` and `signature_help_for_record_pat` share `signature_help_for_record_` for struct/union/variant field lists.
- Tuple helpers cover tuple struct patterns, tuple patterns, and tuple expressions, including rest patterns.

## Control flow

The entry point parses the file, picks a left-biased token at the cursor, skips trivia, descends into macros when possible, and walks parent ancestors. It returns the first relevant context among argument lists, generic argument lists, record expressions/patterns, tuple struct patterns, tuple patterns, and tuple expressions. It skips closing delimiters and stops at multi-line outer expressions to avoid showing irrelevant enclosing-call signatures.

Call signature rendering asks `callable_for_arg_list` for the callable and active parameter, then chooses formatting based on callable kind. It includes async/function names, visible generic parameters, receiver handling, argument labels, fallback rendering for unknown argument-position `impl Trait`, and non-unit return types. Generic signature rendering uses `generic_def_for_node`, accounts for omitted lifetime arguments, appends defaults, and adds associated-type binding placeholders for trait bounds.

## Dependencies

The file depends on HIR callable, type display, generic-definition, documentation, trait, and path-resolution APIs. Syntax dependencies include AST nodes for calls, records, tuples, patterns, generic args, and token traversal. `either`, `itertools`, `FxIndexMap`, and `BTreeSet` support parameter rendering and field ordering.

## Integration points

The returned `SignatureHelp` shape is consumed by IDE/LSP layers that need a signature string plus parameter label ranges. `Documentation::into_owned` makes docs safe to return outside the query. Display output is controlled by `DisplayTarget` and the file/crate edition, so signature help aligns with name rendering elsewhere in the IDE.

## Risks

Correct active-parameter calculation depends on comma counting and delimiter position; malformed or unclosed syntax is explicitly supported but can still produce edge cases. Macro descent can change the token context. Generic handling must compensate for elided lifetime arguments and associated-type bindings only in valid type-bound positions. Fallbacks for unknown types and truncated tuple/field displays trade exactness for useful output.

## Test/build signals

This file has extensive in-file tests using fixture positions and expect output. Coverage includes function calls, methods and associated functions, docs, async functions, function pointers and `Fn*` impls, unclosed calls, generic arguments, associated type bindings, record literals/patterns, tuple expressions, tuple patterns, defaults, and several regressions.
