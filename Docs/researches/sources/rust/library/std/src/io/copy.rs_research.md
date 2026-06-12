# Research: sources/rust/library/std/src/io/copy.rs

## Purpose

`copy.rs` implements `std::io::copy`, copying all bytes from a `Read` source into a `Write` destination while using kernel offload and buffered-specialized userspace fallbacks when possible.

## Important APIs/Data Structures

- Public `copy<R, W>(reader, writer) -> Result<u64>`.
- `kernel_copy(reader, writer)` returns `CopyState::Ended(copied)` or `CopyState::Fallback(copied)`.
- `generic_copy()` selects between reader-side and writer-side specializations.
- `BufferedReaderSpec` specializations for general readers, `&[u8]`, `VecDeque<u8, A>`, and `BufReader<I>`.
- `BufferedWriterSpec` specializations for general writers, `BufWriter<I>`, and `Vec<u8>`.
- `stack_buffer_copy()` is the generic `DEFAULT_BUF_SIZE` userspace loop using `BorrowedBuf`.

## Control Flow

`copy()` first tries platform-specific `kernel_copy`. If the kernel path completes, it returns that byte count. If the kernel path copied some bytes but needs fallback, `generic_copy` copies the remainder and adds the counts.

`generic_copy` compares available read and write buffers. A sufficiently large reader buffer, especially `BufReader`, drives copying by repeatedly filling and writing its internal buffer, then discarding it. Otherwise the writer side is used. `BufWriter` copies directly into its spare capacity with `read_buf`, flushing when less than `DEFAULT_BUF_SIZE` remains. `Vec<u8>` delegates to `read_to_end`. General readers/writers use a stack `MaybeUninit` buffer, retry `Interrupted`, stop on EOF, and write all filled bytes.

## Dependencies

The file depends on `Read`, `Write`, `BufReader`, `BufWriter`, `BorrowedBuf`, `DEFAULT_BUF_SIZE`, `IoSlice`, `MaybeUninit`, `VecDeque`, allocator support, and `crate::sys::io::{kernel_copy, CopyState}`.

## Integration Points

`std::io::copy` is a public API used by filesystem and network code. It integrates with platform-specific copy offload, with `BufReader` and `BufWriter` internals for reduced allocations/copies, and with in-memory sources/destinations through slice, `VecDeque`, and `Vec` specializations.

## Risks

Specialization selection must preserve `Read`/`Write` semantics while optimizing. Byte counts must include kernel-copied and fallback-copied bytes without overflow. The `BufWriter` path relies on `flush_buf()` not deinitializing spare capacity so initialization state can be reused. The `BufReader` specialization relies on `read(&mut [])` filling an empty internal buffer, an explicit implementation coupling. Kernel fallback must not duplicate or drop bytes after partial offload.

## Test/Build Signals

`io/copy/tests.rs` checks basic copying and specializations for `BufWriter`, `BufReader`, `Vec`, `VecDeque`, and slices. Unix benchmarks exercise copying from `/dev/zero` through a large `BufReader` into `/dev/null`. Platform-specific kernel-copy tests elsewhere should confirm offload behavior and fallback accounting.
