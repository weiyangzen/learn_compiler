# Research: sources/rust/library/std/src/io/mod.rs

## Purpose

`mod.rs` is the root of `std::io`. It documents the module, declares submodules, reexports the public API, defines core I/O traits and helper types, and provides default implementations for common read, write, seek, buffering, and iterator behavior.

Within this subset, it is the integration hub for `error.rs`, `impls.rs`, `pipe.rs`, `prelude.rs`, and `stdio.rs`.

## Important APIs/Data Structures

- Public reexports include `Error`, `ErrorKind`, `Result`, `Read`, `Write`, `Seek`, `BufRead`, `BufReader`, `BufWriter`, `LineWriter`, `Cursor`, `IoSlice`, `IoSliceMut`, `stdin`, `stdout`, `stderr`, `pipe`, `PipeReader`, and `PipeWriter`.
- `append_to_string` and its `Guard` maintain `String` UTF-8 invariants while byte-oriented readers append to raw string storage.
- `default_read_to_end`, `default_read_to_string`, `default_read_vectored`, `default_write_vectored`, `default_read_exact`, `default_read_buf`, `default_read_buf_exact`, and `default_write_fmt` implement shared trait behavior.
- `Read`, `Write`, `Seek`, and `BufRead` define the core traits.
- `IoSliceMut` and `IoSlice` wrap platform iovec/WSABUF-compatible slice types and implement cursor advancement.
- `SeekFrom` describes seek origins.
- `IoHandle` marks handle-like types safe for shared handle forwarding.
- Adapter and iterator types include `Bytes`, `Chain`, `Take`, `Split`, and `Lines` through core reexports and local impls.

## Control Flow

Default read paths retry `Interrupted` errors where documented. `default_read_to_end` starts with small probe reads to avoid unnecessary allocation, uses size hints when available, then reads into spare vector capacity with `BorrowedBuf`. It appends any bytes read before returning a non-interrupted error.

`default_read_to_string` uses `append_to_string` rather than arbitrary `read_to_end` overrides, ensuring only appended bytes are UTF-8 checked and the original string remains valid on error or panic. `BufRead::read_line` uses the same helper around the module's own `read_until`.

Default vectored I/O falls back to the first nonempty buffer. `Write::write_all` and `write_all_vectored` loop until all input is consumed, treating zero progress as `WRITE_ALL_EOF`. `write_fmt` has a fast path for statically known strings and otherwise adapts `io::Write` to `fmt::Write`.

`Seek` defaults implement rewind, stream position, stream length, and relative seeking. `BufRead` helper loops search buffered data with `memchr`, consume only used bytes, and stop on delimiter or EOF.

Adapter impls for `Chain` switch from the first reader to the second at EOF. `Take` enforces a byte limit and, when seekable, keeps position and limit synchronized across seeks.

## Dependencies

The module depends on `core::io` for `BorrowedBuf`, `BorrowedCursor`, and core adapter types; on `crate::sys::io` for default buffer size and platform iovec wrappers; and on local submodules `buffered`, `copy`, `cursor`, `error`, `impls`, `pipe`, `prelude`, `stdio`, and `util`.

It uses `Error` constants from `error.rs` for common EOF, write-zero, and invalid UTF-8 failures. It also uses `memchr` for delimiter searches and `MaybeUninit` for array reads.

## Integration Points

All listed files integrate here: `error.rs` supplies `Result` and errors, `impls.rs` attaches traits to common types, `pipe.rs` exports anonymous pipes, `prelude.rs` reexports the main traits, and `stdio.rs` exports global standard streams and print internals.

The default methods here are inherited by nearly every concrete I/O type unless overridden. That makes `Error::is_interrupted`, `BorrowedCursor` safety, and `IoSlice` advancement common behavior across the module.

## Risks

`append_to_string` is unsafe and relies on the caller only appending to the raw vector. Passing an arbitrary `read_to_end` override would risk overwriting existing valid UTF-8, which is why this file uses known default byte readers in string paths.

`default_read_to_end` has complex allocation and initialization heuristics. Incorrect handling can over-initialize, lose data after partial reads, or mishandle readers that return data and errors through `read_buf`.

`Read` is safe to implement, so unsafe consumers must not trust implementations to obey `n <= buf.len()` for memory safety. The docs explicitly call this out.

Vectored advancement must avoid overflow and must panic if asked to advance beyond total slice length. `Take::read_buf` has subtle initialized-memory handling when limiting uninitialized cursors.

## Test/Build Signals

Doctests in this file exercise many public APIs and examples. Unit tests for neighboring modules indirectly cover default errors and trait behavior. `impls/tests.rs`, `pipe/tests.rs`, `stdio/tests.rs`, and `error/tests.rs` each validate pieces reexported or consumed here.

Build signals include successful cfg-gated reexports, stable/unstable feature attributes, and absence of trait-impl conflicts with `core::io` adapter types.
