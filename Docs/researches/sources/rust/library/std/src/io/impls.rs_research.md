# Research: sources/rust/library/std/src/io/impls.rs

## Purpose

`impls.rs` supplies standard `Read`, `Write`, `Seek`, and `BufRead` implementations for common wrapper and in-memory types. It lets references, boxes, byte slices, mutable byte slices, `Vec<u8>`, `VecDeque<u8>`, `BorrowedCursor`, and selected `Arc` handle types participate in the `std::io` trait ecosystem.

## Important APIs/Data Structures

- Forwarding impls for `&mut R`, `&mut W`, `&mut S`, `&mut B`, `Box<R>`, `Box<W>`, `Box<S>`, and `Box<B>`.
- `Read` and `BufRead` for `&[u8]`, where reads advance the slice.
- `Write` for `&mut [u8]`, where writes advance the mutable slice and may short-write at capacity.
- `Write` for `Vec<u8, A>` and `VecDeque<u8, A>`, appending and growing as needed.
- `Read` and `BufRead` for `VecDeque<u8, A>`, consuming bytes from the front.
- `Write` for `BorrowedCursor<'_>` for the unstable `read_buf` feature.
- `Read`, `Write`, and `Seek` for `Arc<T>` when `T: IoHandle` and corresponding `&T` trait impls exist.

## Control Flow

Forwarding impls simply dereference and call the same method on the wrapped object, including optimized methods such as vectored I/O and exact reads.

For `&[u8]`, reads copy the minimum of destination capacity and remaining source length, then replace the slice with the unread tail. Exact-read methods consume all remaining bytes and return `READ_EXACT_EOF` if the source is too short. `read_to_string` validates the entire remaining slice as UTF-8 before appending.

For `&mut [u8]`, writes copy into the writable prefix, then replace the slice with the unwritten tail. `write_all` and `write_all_vectored` return `WRITE_ALL_EOF` if capacity is insufficient.

`Vec<u8>` and `VecDeque<u8>` writes append all input, reserving for vectored writes. `VecDeque` reads use `as_slices()` and may need multiple calls if the ring buffer is discontiguous. Exact reads copy from front and then back slices as needed, draining only after success; on insufficient data they clear the deque and return EOF.

The `BorrowedCursor` writer appends into remaining cursor capacity and reports short writes through `WRITE_ALL_EOF` for all-write operations.

`Arc` impls route through shared-reference trait implementations and are restricted to `IoHandle` types so method calls affect the underlying handle rather than a temporary cursor.

## Dependencies

This file depends on `crate::io` traits and types from `io/mod.rs`: `Read`, `Write`, `Seek`, `BufRead`, `BorrowedCursor`, `IoSlice`, `IoSliceMut`, and `SeekFrom`. It also uses `VecDeque`, `Allocator`, `Arc`, `cmp`, `mem`, `str`, and selected error constants from `io::Error`.

The `VecDeque` string path uses `io::append_to_string` from `io/mod.rs` to preserve UTF-8 invariants.

## Integration Points

These impls make core standard-library containers and wrappers usable with every generic API bounded by `Read`, `Write`, `Seek`, or `BufRead`. They are used by examples and default methods in `io/mod.rs`, by `stdio.rs` through forwarding patterns, and by user code through the public traits.

The slice implementations are especially important because `&[u8]` acts as a simple in-memory reader and `&mut [u8]` as a fixed-size writer. `Vec` and `VecDeque` provide growing sinks for output collection.

## Risks

Slice and cursor impls must correctly advance their internal views; failing to do so could duplicate reads/writes or create infinite loops in default methods.

Exact-read failure behavior intentionally leaves buffer contents unspecified while consuming available input. Changes must preserve documented `Read::read_exact` semantics.

`VecDeque` discontiguous storage is subtle. Methods must handle front/back slices correctly and avoid draining data before allocation or copy failure would make recovery impossible.

`Arc` impls are gated by `IoHandle` because blindly applying them to cursor-like borrowed data would lose state changes after each call.

## Test/Build Signals

`impls/tests.rs` provides benchmarks for slice and vector read/write paths. Functional coverage also comes indirectly from trait tests and doctests in `io/mod.rs`, because those examples rely on slice readers and vector writers.

Compile-time trait resolution is a major signal: these impls must not conflict with core I/O impls or violate allocator-generic forms for `Vec`/`VecDeque`.
