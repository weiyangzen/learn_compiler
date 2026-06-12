# Research: sources/rust/compiler/rustc_lint/src/early/diagnostics.rs

## Purpose

`early/diagnostics.rs` adapts buffered early-lint diagnostic callbacks into the standard `Diagnostic` trait used by lint emission.

## Important APIs/Data Structures

`DiagAndSess<'sess>` stores a boxed callback and a `Session` reference. The callback accepts a diagnostic context handle, lint level, and type-erased session payload, returning a `Diag`.

## Control Flow

When an early lint has been buffered, `early.rs` wraps its callback in `DiagAndSess` and passes it to `EarlyContext::opt_span_lint`. The `Diagnostic` implementation calls the boxed callback with the current diagnostic context, lint level, and stored session reference. This reconstructs the deferred diagnostic at the actual emission point.

## Dependencies

The file depends on `rustc_errors` diagnostic types, `rustc_session::Session`, `std::any::Any` for erased callback payloads, and `DynSend` so buffered callbacks can satisfy compiler threading requirements.

## Integration Points

`DiagAndSess` is imported by `early.rs` and used exclusively for buffered early lints. It bridges `rustc_errors::BufferedEarlyLint` storage with the `LintContext` diagnostic API.

## Risks

The type-erased callback interface is small but sensitive: the callback expects the payload to be a session reference. Changes to callback signatures or threading bounds could break buffered lint emission.

## Test/Build Signals

The strongest signals are early lints that are buffered before traversal reaches their node, especially parse or name-resolution-adjacent lints. A full compiler build catches trait-bound or lifetime regressions in this adapter.
