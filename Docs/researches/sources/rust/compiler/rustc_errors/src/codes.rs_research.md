# Research: sources/rust/compiler/rustc_errors/src/codes.rs

## Purpose
This file defines rustc diagnostic error-code identifiers and maps them to long-form explanation text. It is the crate-local source of `ErrCode` constants such as `E0308` and supports `rustc --explain` and JSON diagnostic explanations.

## Important APIs and data structures
`ErrCode` is a `rustc_index::newtype_index!` wrapper capped at four decimal digits and displayed as `E####`. The `define_error_code_constants_and_diagnostics_table!` macro creates one public constant per code and a lazily initialized `DIAGNOSTICS: LazyLock<FxHashMap<ErrCode, &'static str>>`. `InvalidErrorCode` is the error marker returned by `try_find_description`.

## Control flow
The `rustc_error_codes::error_codes!` macro invokes the local table-building macro with all known numeric codes. At runtime, `try_find_description` performs a map lookup and returns the included markdown explanation or `InvalidErrorCode`. Formatting an `ErrCode` pads the numeric index to four digits.

## Dependencies
This file depends on `rustc_error_codes` for the authoritative code list, `rustc_error_messages` to convert `ErrCode` into a diagnostic argument using its display form, and `../../rustc_error_codes/src/error_codes/E####.md` files for explanations. It uses `FxHashMap` and `LazyLock` for the generated lookup table.

## Integration points
`DiagInner` stores optional `ErrCode` values, human emitters print them in diagnostic headers, and `JsonEmitter` serializes both the code and the optional explanation. `DiagCtxtHandle::print_error_count` uses `try_find_description` to decide which emitted codes can be suggested with `rustc --explain`.

## Risks
The generated constants and included markdown must stay synchronized with `rustc_error_codes::error_codes!`. A missing explanation file would be a compile-time include failure, while an omitted code would make `try_find_description` return `InvalidErrorCode` and suppress detailed explanation hints. The four-digit display format is assumed by diagnostics and documentation URLs.

## Test/build signals
There are no local tests in this file. Build failures catch missing explanation files or macro/API mismatches. Runtime behavior is exercised by diagnostics that carry codes, JSON output tests elsewhere, and UI tests for `--explain` hints.
