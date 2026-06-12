# Research: sources/rust/library/core/src/fmt/builders.rs

## Purpose

This file implements helper builders used by `Formatter` for manual and derived `Debug` output. It covers struct, tuple, list, set, and map layouts, including pretty-print indentation, non-exhaustive markers, closure-based formatting helpers, and `fmt::from_fn`.

## Important APIs and Data Structures

- `PadAdapter` and `PadAdapterState` wrap a formatter buffer and insert four spaces after each newline during pretty `Debug`.
- `DebugStruct`, `DebugTuple`, `DebugSet`, `DebugList`, and `DebugMap` are public builder types returned by `Formatter` methods.
- `DebugInner` shares list-like entry handling for sets and lists.
- Builder methods include `field`, `field_with`, `entry`, `entry_with`, `entries`, `key`, `key_with`, `value`, `value_with`, `finish`, and `finish_non_exhaustive`.
- `from_fn` creates `FromFn<F>`, a wrapper whose `Debug` and `Display` implementations call a provided closure.

## Control Flow

Each builder stores a `fmt::Result` and appends new output with `and_then`, preserving the first formatting error and suppressing later writes once an error occurs. Builders track whether any fields or entries have been emitted to choose the correct opening separators, commas, and closing delimiters.

Pretty mode is detected through `Formatter::alternate()`. In pretty mode, fields and entries are written on separate lines using `PadAdapter::wrap`, which temporarily wraps the underlying buffer while preserving the formatter options. Compact mode writes delimiters and separators inline.

`DebugMap` has additional state: `has_key` ensures `key` and `value` calls alternate correctly. It panics if a value is formatted before a key, a new key starts before the prior value, or `finish` is called with a partial entry.

## Dependencies

The file depends on `crate::fmt::{self, Debug, Formatter}` and the private `Formatter::wrap_buf` hook from `fmt/mod.rs`. It uses the `fmt::Write` trait to route strings and chars into either the real buffer or a padded adapter.

## Integration Points

`fmt/mod.rs` re-exports the public builder types and constructs them through `Formatter::debug_struct`, `debug_tuple`, `debug_list`, `debug_set`, and `debug_map`. Derive helpers in `fmt/mod.rs` also use the builder constructors directly to reduce generated code size. `from_fn` is re-exported as `fmt::from_fn`.

## Risks

Builder output is part of widely observed `Debug` behavior, even though derived `Debug` output is not guaranteed stable. Error propagation must preserve the first sink failure. Pretty indentation is sensitive to newline handling, especially when nested debug output itself emits multi-line text. `DebugMap` panics are intentional API behavior but can surprise users who split key/value calls incorrectly.

## Test and Build Signals

Doctests throughout the file cover compact and non-exhaustive output for each builder. Broader formatting tests should exercise `{:#?}` pretty output, nested builders, formatter errors from custom `Write` sinks, map key/value panic cases, and `from_fn` forwarding for both `Debug` and `Display`.
