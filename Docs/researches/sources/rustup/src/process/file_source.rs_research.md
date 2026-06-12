# Research: sources/rustup/src/process/file_source.rs

## Purpose

This file provides small trait abstractions over stdin and test writers so rustup code can read from real stdin or mocked input and capture output in tests.

## Important APIs and Data Structures

`Stdin` exposes `lock() -> Box<dyn StdinLock>`. `StdinLock` is a marker trait combining `Read + BufRead`. Real implementations wrap `io::Stdin` and `io::StdinLock`. Feature-gated test support defines `TestStdinInner`, `TestStdin`, `TestWriterInner`, and `TestWriter`.

## Control Flow

For OS stdin, `lock` boxes `io::Stdin::lock`. For test stdin, `TestStdinLock` holds a mutex guard around a `Cursor<String>` and delegates `Read`/`BufRead` methods to it. `TestWriter` writes into a shared `Vec<u8>` behind a mutex and ignores flush. Poisoned mutexes recover by taking the inner value.

## Dependencies

It depends on standard `io::{Read, BufRead, Write}`, `Cursor`, `Arc`, and `Mutex`. Test exports are consumed by `process.rs` and `terminal_source.rs`.

## Integration Points

`Process::stdin`, `Process::stdout`, and `Process::stderr` use these abstractions to make CLI prompting and output capture testable without real terminal interaction.

## Risks

The boxed trait object design is simple but hides concrete types. Test writer `flush` is a no-op, which is appropriate for memory capture but may not expose flush-related bugs. Mutex poisoning recovery favors continued test execution over strict failure.

## Test/Build Signals

No local tests are defined. Indirect signal comes from CLI tests that read prompted input or assert captured stdout/stderr through `TestProcess`.
