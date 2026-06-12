# Research: sources/rust/compiler/rustc_ast/src/attr/data_structures.rs

## Purpose

`attr/data_structures.rs` defines `CfgEntry`, the AST-side structured representation for parsed configuration predicates such as `all(...)`, `any(...)`, `not(...)`, booleans, name/value cfgs, and version cfgs.

## Important APIs and Data Structures

- `CfgEntry` variants represent nested cfg expressions with spans: `All`, `Any`, `Not`, `Bool`, `NameValue`, and `Version`.
- `lower_spans` maps every stored span through a caller-provided lowering function.
- `span` returns the entry's own span.
- `is_equivalent_to` compares cfg entries ignoring spans and, for `all`/`any`, ignoring child order.
- `Display` formats cfg entries back into user-readable predicate syntax.

## Control Flow

`lower_spans` recursively descends into nested `All`, `Any`, and `Not` entries and rewrites spans in place, while leaf variants rewrite only their own span. `is_equivalent_to` recursively compares structural shape and values, with unordered matching for `All` and `Any`. Formatting delegates nested list output to a helper and emits name/value entries with escaped string debug formatting.

## Dependencies

The file depends on `Span` and `Symbol` from `rustc_span`, `ThinVec` for compact child lists, `RustcVersion` from `attr::version`, and derive macros from `rustc_macros` for encoding, decoding, and stable hashing.

## Integration Points

`CfgEntry` is used by `ast.rs` through `EarlyParsedAttribute::CfgTrace`, making parsed cfg data available without repeatedly reparsing attribute token streams. Attribute parsing, cfg evaluation, diagnostics, and span lowering can share this structured form.

## Risks

Equivalence intentionally ignores spans and child order for `all` and `any`; callers that need source-order-sensitive diagnostics must not use it as a full equality substitute. The `Version(None, _)` display path emits nothing, so formatting incomplete version entries may be ambiguous. Recursive structures rely on stack depth proportional to cfg nesting.

## Test and Build Signals

Build-time derive checks cover encoding and stable hashing. Good behavioral signals include cfg parsing tests, cfg equivalence tests with reordered `all`/`any` inputs, span-lowering tests, and diagnostics that print nested cfg predicates.
