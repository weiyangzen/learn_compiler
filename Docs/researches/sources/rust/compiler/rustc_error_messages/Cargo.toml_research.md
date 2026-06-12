# Research: sources/rust/compiler/rustc_error_messages/Cargo.toml

## Purpose

This manifest defines `rustc_error_messages`, the crate that provides diagnostic message data structures and Fluent/ICU integration for translated compiler diagnostics.

## Important APIs/Data Structures

The package is `rustc_error_messages`, edition `2024`. Dependencies include `fluent-bundle`, ICU list/locale crates, `intl-memoizer`, `unic-langid`, `rustc_baked_icu_data`, `rustc_data_structures`, `rustc_macros`, `rustc_serialize`, and `rustc_span`.

## Control Flow

Cargo resolves Fluent and ICU dependencies plus rustc internal support crates. The crate source uses these dependencies to represent diagnostic messages, arguments, spans, and locale-aware list formatting.

## Dependencies

External dependencies provide localization primitives and memoization. Rustc dependencies provide stable maps, derive macros, serialization, baked locale data, and span types.

## Integration Points

The crate is consumed by `rustc_errors` and diagnostic derives. It is the boundary between compiler diagnostics and translatable message rendering.

## Risks

Version drift in Fluent or ICU crates can affect formatting behavior and binary size. Baked ICU data must match runtime formatter expectations. Removing derive or serialization dependencies would break diagnostic data transport.

## Test/Build Signals

Build success confirms dependency compatibility. Diagnostic UI tests and localization/list-formatting tests are the important behavioral signals.
