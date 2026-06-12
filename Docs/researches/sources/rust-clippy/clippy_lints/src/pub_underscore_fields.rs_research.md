# Research: sources/rust-clippy/clippy_lints/src/pub_underscore_fields.rs

## Purpose
Warns on public struct fields whose names begin with `_`, because the naming convention implies unused/private data.

## Important APIs/Data Structures
Defines `PUB_UNDERSCORE_FIELDS` and `PubUnderscoreFields`, configured by `PubUnderscoreFieldsBehaviour`.

## Control Flow
`check_item` filters to structs, chooses a visibility predicate based on configuration, then reports fields that start with `_`, are visible, are not `#[doc(hidden)]`, and are not `PhantomData`.

## Dependencies
Uses `Conf`, effective visibilities, `is_doc_hidden`, HIR field definitions, lang item `PhantomData`, and `span_lint_hir_and_then`.

## Integration Points
Standalone late lint pass.

## Risks
Configuration changes whether all explicitly public fields or only reachable fields are linted. Visibility span handling matters for restricted `pub(...)` forms.

## Test/Build Signals
Tests should cover exported and non-exported fields, `pub(crate)`, config modes, doc-hidden fields, PhantomData fields, and private underscore fields.
