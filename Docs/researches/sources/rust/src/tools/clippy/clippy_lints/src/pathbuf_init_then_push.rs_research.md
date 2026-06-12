# Research: sources/rust/src/tools/clippy/clippy_lints/src/pathbuf_init_then_push.rs

## Purpose

Detects creating a `PathBuf` and immediately calling `push`, suggesting `PathBuf::from` or `.join()` in a single expression.

## Important APIs/Data Structures

`PathbufThenPush` stores an optional `PathbufPushSearcher`. The searcher records the local id, whether the initial statement was a let binding, optional type span, initializer, push argument, name, and diagnostic span.

## Control Flow

The pass resets state at block boundaries, records mutable `PathBuf` let bindings or assignments, then inspects the following statement for a `.push(arg)` call on the same local. If found, it combines spans and builds either `PathBuf::from("literal")` for `PathBuf::new()` plus string literal or `initializer.join(arg)`.

## Dependencies

Depends on HIR locals/statements/method calls, diagnostic items for `PathBuf`, source-text recovery, cfg-span suppression, snippets, and diagnostics.

## Integration Points

Standalone late pass. Its state machine relies on traversal order and block hooks to detect only immediate next-statement pushes.

## Risks

Only immediate pushes are considered. Suggestions require source text for the initializer and argument and are suppressed across cfg spans.

## Test/Build Signals

Signals include UI tests for let and assignment forms, type annotations, `PathBuf::new` string literals, `.join()` fallback, non-immediate pushes, cfg spans, and macro suppression.
