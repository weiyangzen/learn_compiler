# Research: sources/rust/compiler/rustc_privacy/src/errors.rs

## Purpose

This file defines diagnostic payloads for rustc privacy errors and lints. It covers private field construction, private item access, private-in-public interface leaks, effective visibility reporting, private dependency leaks, unnameable reachable types, and `private_interfaces`/`private_bounds` lint messages.

## Important APIs/Data Structures

- `FieldIsPrivate` reports E0451 for private fields in struct/variant construction and carries primary spans, optional struct span, field names, labels, and pluralization count.
- `FieldIsPrivateLabel` provides subdiagnostics for update syntax and ordinary private-field labels.
- `ItemIsPrivate` reports named private item access.
- `UnnamedItemIsPrivate` reports private unnamed items.
- `InPublicInterface` reports E0446 private items leaking through public interfaces.
- `ReportEffectiveVisibility` emits a generic effective-visibility diagnostic string.
- `FromPrivateDependencyInPublicInterface` reports public interfaces exposing items from private dependencies.
- `UnnameableTypesLint` reports reachable items that cannot be named at the required visibility.
- `PrivateInterfacesOrBoundsLint` backs the newer `private_interfaces` and `private_bounds` lints.

## Control Flow

There is no procedural analysis in this file. Privacy checking code elsewhere constructs these diagnostic structs/enums and emits them through rustc diagnostics. The derive attributes encode primary spans, labels, notes, codes, and pluralized messages.

## Dependencies

It depends on `rustc_errors::codes::*`, `rustc_errors::{DiagArgFromDisplay, MultiSpan}`, `rustc_macros::{Diagnostic, Subdiagnostic}`, and `rustc_span::{Span, Symbol}`.

## Integration Points

The file integrates with rustc’s diagnostic derive system and the privacy analysis crate declared by `Cargo.toml`. Callers supply preformatted descriptions through `DiagArgFromDisplay`, spans from HIR/type analysis, and crate symbols for private dependency reporting.

## Risks

Diagnostic structs are tightly coupled to macro attribute field names; renaming fields or changing types can break derives. Pluralized private-field messages depend on accurate `len` and `rest_len` values from callers. `ReportEffectiveVisibility` accepts a free-form message string, so caller-side consistency matters. These diagnostics represent stable compiler error codes E0451 and E0446, so wording changes may require UI test updates.

## Test/Build Signals

Build signals come from successful diagnostic macro expansion. Behavioral signals are rustc UI tests for privacy errors/lints, especially E0451, E0446, private dependency public-interface leaks, unnameable types, `private_interfaces`, and `private_bounds`.
