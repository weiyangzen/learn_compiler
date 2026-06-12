# Research: sources/rust/compiler/rustc_ast_pretty/src/pp.rs

## Purpose

This file implements the low-level pretty-printing engine used by Rust AST rendering. It is a Rust implementation of Oppen's pretty-printing algorithm, buffering tokens and deciding whether blocks fit on one line or must break with consistent or inconsistent indentation.

## Important APIs/Data Structures

- `Breaks` is the public enum selecting `Consistent` or `Inconsistent` block breaking.
- `Printer` is the main state machine. It owns output text, line space, buffered token entries, scan and print stacks, indentation state, and the last printed token.
- `BoxMarker` is a must-use marker returned when a formatting box is opened. It must be consumed by `Printer::end`; dropping it panics.
- Internal `Token` variants are `String`, `Break`, `Begin`, and `End`.
- `BreakToken`, `BeginToken`, `IndentStyle`, `PrintFrame`, and `BufEntry` represent formatting metadata and pending size calculations.
- Public writer methods include `word`, `space`, `nbsp`, `zerobreak`, `hardbreak`, `trailing_comma`, `trailing_comma_or_space`, `popen`, `pclose`, `ibox`, `cbox`, `rbox`, `visual_align`, `end`, and `eof`.

## Control Flow

The printer has an input-side scan process and output-side print process. Opening boxes, breaks, strings, and ends feed tokens into a ring buffer while `scan_stack` tracks unresolved block sizes. `check_stream` forces progress when the buffered content exceeds available line space. `check_stack` resolves pending sizes for breaks and begin/end pairs.

`advance_left` prints completed buffered entries. `print_begin` decides whether a block fits or becomes broken, pushing a `PrintFrame`. `print_break` either emits buffered spaces or writes a newline and indentation. `print_string` flushes pending indentation lazily before appending text. `scan_eof` finalizes pending tokens, and `eof` returns the completed string.

The box API enforces pairing: `scan_begin` returns `BoxMarker`, `scan_end` consumes and forgets it, and `Drop` panics if a marker is abandoned.

## Dependencies

- `ring::RingBuffer` stores buffered token entries with stable abstract indices.
- `std::borrow::Cow` allows string tokens to be borrowed or owned.
- `std::collections::VecDeque` backs the scan stack.
- `std::{cmp, iter}` supports line-space clamping and efficient indentation output.

## Integration Points

`pprust::state` builds Rust-specific formatting on top of this generic printer. Higher-level code uses boxes and breaks to describe possible layouts; this engine chooses final line breaks according to `MARGIN` and `MIN_SPACE`. The `last_token` helpers allow Rust-specific printing to avoid unwanted leading spaces or duplicate hardbreaks.

## Risks

Box pairing is critical: missing `end` calls can panic or leave output unflushed. The algorithm relies on signed size arithmetic and sentinel `SIZE_INFINITY`, so careless changes can cause overflow, underflow, or bad line-breaking. `replace_last_token_still_buffered` is explicitly dangerous because it mutates buffered layout state after token insertion. Since diagnostics and pretty-printed source depend on stable formatting, small changes can cause broad test churn.

## Test/Build Signals

Signals include pretty-printer unit tests, `pprust` output tests, compiler UI tests with suggestions, and any test that compares formatted AST/token output. Build signals include the negative impls for `BoxMarker` and typechecking against the ring buffer API. Runtime assertions can surface as `BoxMarker not ended with Printer::end()` panics in tests.
