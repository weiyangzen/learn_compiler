# Research: sources/rust-clippy/clippy_lints/src/infallible_try_from.rs

## Purpose
`infallible_try_from.rs` implements `INFALLIBLE_TRY_FROM`. It reports manual `TryFrom` impls whose associated `Error` type is uninhabited, recommending `From` instead.

## Important APIs/data structures
The stateless `InfallibleTryFrom` pass inspects `ItemKind::Impl`, trait references, associated items, and type inhabitation. It uses `AssocTag::Type` to find the `Error` associated type and `MultiSpan` to label both the impl and the error type.

## Control flow
`check_item` returns unless the item is an impl of the diagnostic `TryFrom` trait. For each associated type named `Error`, it obtains the instantiated type and asks `is_inhabited_from` in the current typing environment. If the error type is uninhabited, it emits a lint over the impl definition with a secondary label on the associated type span.

## Dependencies
The lint depends on rustc trait diagnostic items, associated item queries, type normalization/identity instantiation, and inhabitedness analysis.

## Integration points
`lib.rs` registers `InfallibleTryFrom` as a late pass. It integrates with the standard library's `TryFrom` diagnostic item rather than path text, so renamed imports and fully qualified paths are handled by resolution.

## Risks
The lint assumes an uninhabited error type makes the conversion semantically infallible. It intentionally does not generate an automated rewrite because changing `TryFrom` to `From` affects trait APIs, method names, and callers.

## Test/build signals
Tests should cover `Infallible`, never-like custom empty enums, inhabited errors, imported or qualified `TryFrom`, generic impls, and label spans. Build risks are mainly associated item query changes and inhabitedness API changes.
