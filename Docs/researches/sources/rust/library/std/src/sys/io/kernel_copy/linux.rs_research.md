# Research: sources/rust/library/std/src/sys/io/kernel_copy/linux.rs

## Purpose
This file implements Linux/Android `io::copy` specialization using kernel-assisted copying through `copy_file_range`, `sendfile`, and `splice` when safe.

## Important APIs/Data Structures
Public API is `kernel_copy`. Important internals include `FdMeta`, `FdHandle`, `CopyParams`, `Copier`, specialization traits `CopyRead`/`CopyWrite`, `CopyResult`, `copy_regular_files`, `sendfile_splice`, and `SpliceMode`. It has implementations for `File`, `TcpStream`, `UnixStream`, pipes, child stdio, stdio locks, `Take`, `BufReader`, `BufWriter`, and `CachedFileMetadata`.

## Control Flow
Generic readers/writers return `CopyState::Fallback(0)`. Specialized std-owned types expose raw fds and metadata hints. Before bypassing wrappers, the copier drains buffered readers into the writer and flushes buffered writers. It then tries `copy_file_range` for regular file candidates, `sendfile` for suitable mmapable sources, and `splice` when a pipe/fifo may be involved, updating `Take` limits with bytes actually copied. Unsupported syscall combinations fall back with the number of bytes already written.

## Dependencies
It depends on libc errno constants, `sendfile64`, optional `splice`, weak `syscall!` bindings, `File`, `TcpStream`, `UnixStream`, pipe and process stdio types, atomic feature caches, `cvt`, and Unix fd traits.

## Integration Points
Selected by `kernel_copy/mod.rs` for Linux and Android. The result plugs into `io::copy` to continue in the generic read/write loop when `CopyState::Fallback(n)` is returned.

## Risks
The specialization must preserve `Read`/`Write` semantics despite bypassing trait methods. `safe_kernel_copy` prevents file-to-pipe/socket zero-copy cases where later file modifications could become visible. Kernel syscalls have many historical bugs and filesystem restrictions, so fallback decisions and byte accounting are critical. Specialization applies only to std-owned types, creating possible performance cliffs for user wrappers.

## Test/Build Signals
`linux/tests.rs` covers wrapper draining, `Take` limits, append-mode sinks, and avoiding unsafe file-to-pipe splicing. Benchmarks cover file-to-file, file-to-socket, file-to-Unix-stream, and socket-pipe-socket copies.
