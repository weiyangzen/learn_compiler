# Research: sources/rust/compiler/rustc_attr_parsing/src/attributes/diagnostic/on_unimplemented.rs

## Purpose
Parses both legacy `#[rustc_on_unimplemented(...)]` and namespaced `#[diagnostic::on_unimplemented(...)]` into one semantic directive for trait diagnostics.

## Important APIs/data structures
`OnUnimplementedParser` is a stateful `AttributeParser` with a span and merged `Directive`. It uses `Mode::RustcOnUnimplemented` for the legacy form and `Mode::DiagnosticOnUnimplemented` for the namespaced form, producing `AttributeKind::OnUnimplemented`.

## Control flow
Each accepted attribute path calls shared list/directive parsing in the corresponding mode. `merge_directives` combines notes while linting duplicate `message`/`label`; it errors if rustc and namespaced forms are mixed or multiple rustc forms appear. Finalization emits the attribute when any matching span was recorded.

## Dependencies
Relies on `diagnostic::mod` helpers, `AcceptMapping`, parser prelude imports, and target/lint infrastructure.

## Integration points
Supplies trait on-unimplemented diagnostics with parsed messages, labels, notes, parent labels, and legacy `on(...)` filters.

## Risks
Legacy mode has broader option/filter semantics than namespaced mode. Mixing behavior is intentionally strict and must remain compatible with existing rustc UI diagnostics.

## Test/build signals
Test both spellings, mixed duplicate error, `on(...)` filters for legacy form, required option lints, format placeholders, and final `AttributeKind` shape.
