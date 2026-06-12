# Research: sources/rust/src/tools/rust-analyzer/crates/ide-completion/src/render/variant.rs

## Purpose

`render/variant.rs` provides shared literal-formatting utilities for structs, unions, and enum variants. It does not build full completion items itself except through reusable data, but it controls field visibility, label/lookup formatting, and tuple/record literal snippet text.

## Important APIs/Data Structures

- `RenderedLiteral` contains `literal` insertion text and `detail` display text.
- `render_record_lit` formats record constructors and can use in-scope locals as shorthand fields.
- `render_tuple_lit` formats tuple constructors.
- `visible_fields` filters fields by visibility and detects omitted/private/non-exhaustive fields.
- `format_literal_label` and `format_literal_lookup` standardize menu labels and lookup strings for ADT literal completions.

## Control Flow

Record and tuple rendering short-circuit to the bare path when snippets are unavailable. With snippets enabled, record rendering walks fields and either emits shorthand local tabstops when a matching local type unifies deeply with the field type or emits `field: ${n:()}` placeholders. Tuple rendering emits positional placeholders. `visible_fields` compares original and visible field counts and checks foreign `#[non_exhaustive]` attributes to decide whether fields were omitted.

## Dependencies

The module depends on `CompletionContext`, HIR field visibility/type/display APIs, HIR attrs/crate visibility traits, `SnippetCap`, `StructKind`, and `itertools` formatting.

## Integration Points

`render/literal.rs`, `render/pattern.rs`, and `render/union_literal.rs` all use this module. Changes here affect struct literals, enum variant literals, union literals, and pattern completions.

## Risks

- Field visibility and non-exhaustive logic is shared across several renderer families; regressions have broad impact.
- Local shorthand selection uses deep type unification and can produce surprising insertions if expected local names collide with field names.
- Label and lookup formatting differs when snippets are disabled, which can change filtering and display behavior.

## Test/Build Signals

Signals are spread across literal, record, pattern, and render tests. Important expected outputs include `Name {…}` vs `Name`, tuple `Name(…)`, shorthand field snippets, and `..` for omitted fields.
