# Research: sources/rust/library/std/src/sys/io/kernel_copy/linux/tests.rs

## Purpose
This file tests and benchmarks Linux kernel-copy specialization used by `io::copy`.

## Important APIs/Data Structures
Tests call `io::copy` with `File`, `BufReader`, `BufWriter`, `Take`, pipes, and Unix file extensions. Benchmarks use files, TCP streams, Unix streams, and pipes.

## Control Flow
`copy_specialization` constructs nested buffered/take wrappers, verifies buffered source data drains first, sink buffers flush, and take limits are updated. `copies_append_mode_sink` verifies append-mode output still copies correctly when optimized syscalls may reject `O_APPEND`. `dont_splice_pipes_from_files` confirms file-to-pipe copy does not expose later source-file modifications through zero-copy. Benchmarks set up different fd combinations and repeatedly copy fixed-size data.

## Dependencies
It depends on `tmpdir`, Unix fd traits, `OpenOptions`, `Read`, `Write`, `Seek`, pipes, networking, threads, and internal `sendfile_splice` for one benchmark probe.

## Integration Points
These tests guard `linux.rs` behavior as observed through public `io::copy`. They also protect the fallback contract between kernel-copy specialization and the generic copy loop.

## Risks
Benchmarks are environment-sensitive and may skip or behave differently depending on kernel support. Tests use filesystem and pipe behavior that can vary by platform/kernel, but they target Linux semantics.

## Test/Build Signals
The file itself provides unit tests and benchmarks. Passing Linux std tests are the primary correctness signal.
