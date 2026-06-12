# Research: sources/rust/library/std/src/io/buffered/bufreader.rs

## Purpose

`bufreader.rs` implements `BufReader<R>`, a buffered adapter that reduces small repeated reads from an underlying `Read` source by keeping an internal `Buffer`.

## Important APIs/Data Structures

- `BufReader<R> { buf: Buffer, inner: R }` wraps an arbitrary reader.
- Constructors: `new`, `with_capacity`, crate-private `try_new_buffer`, and `with_buffer`.
- Accessors: `get_ref`, `get_mut`, `buffer`, `capacity`, `into_inner`, and crate-private `discard_buffer`.
- Unstable `peek(n)` fills enough buffered bytes to inspect ahead without consuming.
- `seek_relative` can adjust position within the current buffer without touching the inner reader.
- `Read`, `BufRead`, `Seek`, `Debug`, `SpecReadByte`, and `SizeHint` implementations define the adapter behavior.

## Control Flow

Small reads call `fill_buf()`, copy from the internal buffer, then `consume()` the copied bytes. Large reads bypass the buffer when no buffered data is pending and the caller's destination is at least the internal capacity. `read_exact` and `read_buf_exact` have fast paths when the buffer already contains enough bytes. `read_to_end` drains pending buffered bytes into the destination, discards the buffer, then delegates to the inner reader.

`peek(n)` repeatedly backshifts consumed bytes if necessary and calls `Buffer::read_more()` until at least `n` bytes or EOF is reached. `seek` adjusts `SeekFrom::Current` by subtracting unread buffered bytes, always discards the buffer, and handles `i64` underflow with two underlying seeks. `stream_position` queries the inner position and subtracts unread buffered length without discarding.

## Dependencies

The file depends on `buffer::Buffer`, `Read`, `BufRead`, `BorrowedCursor`, `IoSliceMut`, `Seek`, `SeekFrom`, `SpecReadByte`, `DEFAULT_BUF_SIZE`, and `SizeHint`. It also depends on default helper functions such as `default_read_exact`, `default_read_buf_exact`, and unsafe `append_to_string` for efficient string reads.

## Integration Points

`BufReader` is exported through `io::buffered::mod.rs` and used by `std::io::BufReader`, `StdinLock`-style buffered reads, and `io::copy`'s buffered-reader specialization. Its `buffer()`/`discard_buffer()` internals are used by copy optimizations, while `Seek` behavior must align with the public `Seek` trait.

## Risks

The main correctness risks are stale buffered bytes after seeking, losing data when `into_inner()` is called with unread buffer contents, off-by-one errors in `seek_relative`, and unsound assumptions around initialized buffer memory delegated to `Buffer`. `stream_position` can panic when the inner reader's position is inconsistent with the buffer. UTF-8 handling in `read_to_string` must avoid appending invalid partial sequences.

## Test/Build Signals

Relevant tests are in `io/buffered/tests.rs`: buffered read paths, `read_buf`, `seek`, `seek_relative`, `stream_position` panic behavior, invalidation after read/seek, underflow handling, and buffer consumption by `read_to_end`/`read_to_string`. Build signals include specialization users in `io/copy.rs` and successful docs for stable methods plus the unstable `bufreader_peek` gate.
