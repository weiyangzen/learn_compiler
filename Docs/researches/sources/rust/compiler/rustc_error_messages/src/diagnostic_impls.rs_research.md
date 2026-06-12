# Research: sources/rust/compiler/rustc_error_messages/src/diagnostic_impls.rs

## Purpose

`diagnostic_impls.rs` provides `IntoDiagArg` implementations for common Rust and rustc types so they can be interpolated into diagnostic messages.

## Important APIs/Data Structures

`DiagArgFromDisplay<'a>` adapts arbitrary `Display` values. Exported macro `into_diag_arg_using_display!` generates display-based conversions. Internal macro `into_diag_arg_for_number!` handles numeric types, preserving small values as `DiagArgValue::Number` and stringifying large values. Implementations cover bools, chars, character lists, symbols, strings, paths, C strings, `SmallCStr`, and `Backtrace`.

## Control Flow

Most conversions call `to_string` and delegate to `String::into_diag_arg`. Numeric conversions try `TryInto<i32>` first because Fluent numbers are represented safely for that range; values outside it become strings. `Vec<char>` becomes a list value formatted later with locale-aware "and" separators.

## Dependencies

The module depends on `std` formatting/path/process/backtrace types, `rustc_span::edition::Edition`, `rustc_span` identifiers and symbols, `rustc_data_structures::small_c_str::SmallCStr`, and the parent crate's `DiagArgValue` and `IntoDiagArg`.

## Integration Points

Diagnostic derive macros and manual diagnostic construction rely on these implementations to turn struct fields into values usable by Fluent rendering.

## Risks

Stringifying values too early can lose structured formatting opportunities. Large numeric values intentionally become strings, which may affect localization/pluralization. The `path` parameter is ignored by these basic implementations but remains part of the trait contract for values with shortening logic.

## Test/Build Signals

Tests should cover numeric boundary behavior, bool and char formatting, path display, symbol conversion, list formatting handoff, and display-adapter conversions. Build success validates coherence with external rustc types.
