# Research: sources/rust/library/std/src/io/buffered/mod.rs

## Purpose

`buffered/mod.rs` is the module root for buffered I/O adapters. It wires together `BufReader`, `BufWriter`, `LineWriter`, their tests, and shared error types.

## Important APIs/Data Structures

- Submodules: `bufreader`, `bufwriter`, `linewriter`, `linewritershim`, and test module.
- Public exports: `BufReader`, `BufWriter`, `LineWriter`, and `WriterPanicked`.
- `IntoInnerError<W>(W, Error)` carries a buffered writer plus the error produced while flushing it.
- `IntoInnerError` methods: `error`, `into_inner`, `into_error`, `into_parts`, and private `new`/`new_wrapped`.
- Trait impls: `From<IntoInnerError<W>> for Error`, `error::Error`, and `Display`.

## Control Flow

The module itself mostly re-exports and defines `IntoInnerError`. `BufWriter::into_inner` constructs `IntoInnerError<BufWriter<W>>` when flushing fails. `LineWriter::into_inner` uses `new_wrapped` to convert that error into one containing `LineWriter<W>`. Consumers can then inspect the error, recover the writer, extract owned parts, or convert directly into `io::Error`.

## Dependencies

The module depends on internal buffered submodules, `crate::io::Error`, and formatting/error traits from `crate::{error, fmt}`.

## Integration Points

This is the public `std::io` buffered adapter aggregation point. `IntoInnerError` is shared by `BufWriter` and `LineWriter`, so its API must support recovery for both direct and wrapper adapters. `LineWriterShim` remains private to the module but is imported for wrapper implementations.

## Risks

`IntoInnerError` is stable API, so changing field meaning, display behavior, or recovery methods risks compatibility. The ordering returned by `into_parts()` is `(Error, W)`, while `BufWriter::into_parts()` uses `(W, Result<Vec<u8>, WriterPanicked>)`; confusing the two can lead to user-facing API mistakes. `new_wrapped` must preserve the original error exactly while transforming only the writer wrapper.

## Test/Build Signals

Signals include `BufWriter::into_inner` and `LineWriter::into_inner` tests, rustdoc examples for `IntoInnerError` recovery, trait bounds for `Error` and `Display`, and all buffered module tests compiling through the public `std::io` re-exports.
