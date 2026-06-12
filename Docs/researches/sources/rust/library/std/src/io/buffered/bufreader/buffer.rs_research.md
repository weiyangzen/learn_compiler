# Research: sources/rust/library/std/src/io/buffered/bufreader/buffer.rs

## Purpose

`buffer.rs` encapsulates `BufReader`'s raw buffer management. It centralizes initialization tracking and index invariants so higher-level read paths can operate on slices without repeated bounds checks.

## Important APIs/Data Structures

- `Buffer` owns `Box<[MaybeUninit<u8>]>`, `pos`, `filled`, and `initialized`.
- Invariants: bytes `0..filled` are initialized, and `pos <= filled`.
- Constructors: `with_capacity` and fallible `try_with_capacity`.
- Accessors: `buffer`, `capacity`, `filled`, `pos`, and test-only `initialized`.
- Mutation helpers: `discard_buffer`, `consume`, `consume_with`, `unconsume`, `read_more`, `backshift`, and `fill_buf`.

## Control Flow

`fill_buf()` refills the whole backing allocation only when `pos >= filled`. It wraps the buffer in `BorrowedBuf`, marks it initialized when the allocation has previously been fully initialized, calls `reader.read_buf`, resets `pos`, updates `filled`, and records whether the full allocation is now initialized.

`read_more()` appends into spare capacity after `filled` without discarding existing bytes. `backshift()` moves unread bytes down to index zero so more bytes can be appended. `consume()` advances `pos` up to `filled`, `unconsume()` backs up saturatingly, and `consume_with()` exposes a claimed slice only if enough unread bytes are available.

## Dependencies

The file depends on `Box::new_uninit_slice`/`try_new_uninit_slice`, `MaybeUninit`, `BorrowedBuf`, `Read::read_buf`, `ErrorKind::OutOfMemory`, and `cmp` for clamped consumption.

## Integration Points

`BufReader` uses `Buffer` for every read, peek, seek-relative, and buffer-inspection operation. `initialized()` is intentionally test-only and checked by `bufreader_full_initialize`. The `BorrowedBuf` integration is important for `Read` implementations that can skip defensive initialization once the buffer is known initialized.

## Risks

Unsoundness is possible if `filled`, `pos`, or `initialized` are updated inconsistently, because `buffer()` uses unsafe `assume_init_ref` on `pos..filled`. `read_more()` must not write past capacity, and `backshift()` must preserve initialized data. The `initialized` flag is performance-sensitive: failing to set it can regress `read_buf`, while setting it too early could expose uninitialized memory.

## Test/Build Signals

Signals include buffered reader tests for partial reads, `peek`-style backshifting, consume/unconsume through `seek_relative`, and `bufreader_full_initialize`, which asserts that a reader that initializes the whole buffer but returns one byte sets the tracking flag. Miri and sanitizers are especially useful because most safety here is invariant-based.
