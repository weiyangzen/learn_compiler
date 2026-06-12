# Research: sources/rust/library/std/src/error.rs

## Purpose

This file exposes `std::error::Error` from core and implements the unstable `Report` error reporter. `Report` formats an error plus its source chain either as a single line or as a pretty multi-line report, optionally including a provided backtrace.

## Important APIs/Data Structures

- Re-exports stable `core::error::Error`.
- Re-exports unstable generic member-access APIs: `Request`, `request_ref`, and `request_value`.
- Defines unstable `Report<E = Box<dyn Error>>` with fields `error`, `show_backtrace`, and `pretty`.
- Public methods: `Report::new`, `pretty`, and `show_backtrace`.
- Internal methods: `backtrace`, `fmt_singleline`, and `fmt_multiline`.
- Defines `Indented<'a, D>` to indent multi-line source errors while writing to a formatter.

## Control Flow

`Report::new` delegates through `From<E>`. Formatting chooses between `fmt_singleline` and `fmt_multiline` based on the `pretty` flag, and `Debug` intentionally delegates to `Display`. Single-line formatting writes the top error and then appends each source separated by `: `. Multi-line formatting writes the top error, then a `Caused by:` section; it numbers sources when there is more than one nested cause and indents continuation lines through `Indented`. If `show_backtrace` is enabled, `backtrace` first asks the root error for a `Backtrace`, then searches the source chain for the first provided backtrace.

## Dependencies

The file depends on `crate::backtrace::Backtrace`, `crate::fmt::{self, Write}`, and core error APIs. Its backtrace lookup relies on the generic member-access mechanism exposed by `request_ref`.

## Integration Points

`Report` integrates with ordinary error chains via `Error::source()` and with `Result` ergonomics through `From<E>`, making `?` conversion possible for `main` return types. It integrates with panic and `main` output conventions by making `Display` and `Debug` identical. Backtrace integration depends on errors implementing `provide` to supply a `Backtrace`.

## Risks

- `Report` is unstable, so API shape and formatting are not yet permanent.
- The reporter supports non-`'static`, non-`Send`, and non-`Sync` wrapped errors, but source traversal is limited by the `Error::source` contract.
- Backtrace selection uses the first backtrace found from the outer error or its sources; this may not be the deepest or most relevant backtrace.
- Formatting behavior is user-visible in panic and `main` error output, so changes can affect diagnostics and doctests.
- `Indented` must preserve formatter errors and handle multi-line source messages without dropping indentation.

## Test/Build Signals

There are no local unit tests. The file contains extensive doctests, including `should_panic` examples, feature-gated `error_reporter` examples, and `error_generic_member_access` examples for backtraces. Build signals include unstable feature attributes, `Display`/`Debug` impls, and successful use of core error re-exports.
