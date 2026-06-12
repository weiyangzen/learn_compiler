# Research: sources/rust-clippy/tests/ui/unused_io_amount.rs

## Purpose

This UI test exercises `clippy::unused_io_amount` when `Read` or `Write` byte counts are ignored through `?`, `unwrap`, vectored IO, async futures IO, and related control-flow forms.

## Important APIs/Data Structures

Primary lint surface: `clippy::needless_pass_by_ref_mut`, `clippy::redundant_pattern_matching`, `clippy::unused_io_amount`, `clippy::redundant_closure` and related diagnostics. Functions: `question_mark`, `unwrap`, `vectored`, `ok`, `or_else`, `or`, `combine_or`, `is_ok_err`, and 27 more. Structs: `Reader`. Enums: `Error`. Imports and extern crates include `futures`, `futures::io::{AsyncRead, AsyncReadExt, AsyncWrite, AsyncWriteExt}`, `std::io::{self, Read}`, `tokio::io::{AsyncRead as TokioAsyncRead, AsyncReadExt as _, AsyncWrite as TokioAsyncWrite, AsyncWriteExt as _}`.

## Control Flow

`main` drives the primary positive and negative examples; async functions or blocks check behavior after async lowering; match expressions cover branch-sensitive diagnostics; impl blocks check method, trait, and associated-item contexts. Expected diagnostics are encoded with 28 `//~` annotations.

## Dependencies

Code dependencies are local/std paths or listed extern crates: `futures`, `futures::io::{AsyncRead, AsyncReadExt, AsyncWrite, AsyncWriteExt}`, `std::io::{self, Read}`, `tokio::io::{AsyncRead as TokioAsyncRead, AsyncReadExt as _, AsyncWrite as TokioAsyncWrite, AsyncWriteExt as _}`. The fixture depends on `futures` traits for async IO examples.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/unused_io_amount.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

async lowering can hide awaits or move them into generated state machines.

## Test/Build Signals

Important signals: 28 expected diagnostic annotations. Most common expected diagnostics: `unused_io_amount` (28). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
