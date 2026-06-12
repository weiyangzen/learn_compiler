# Research: sources/rust/library/std/src/sys/pipe/unix.rs

## Purpose

This file implements anonymous pipe creation for Unix-like platforms with close-on-exec handling.

## Important APIs/Data Structures

`Pipe` is aliased to `FileDesc`. The public function is `pipe`.

## Control Flow

`pipe` fills a two-element fd array. On targets with `pipe2`, it calls `libc::pipe2` with `O_CLOEXEC` for atomic close-on-exec setup. Other targets call `libc::pipe`, wrap both fds, and set close-on-exec on each descriptor.

## Dependencies

The file depends on libc, `FromRawFd`, `FileDesc`, `cvt`, and target cfgs for `pipe2` availability.

## Integration Points

Unix process spawning and std I/O piping use this implementation. The returned `FileDesc` values integrate with raw fd traits and process stdio conversion.

## Risks

Fallback `pipe` plus later `set_cloexec` is not atomic and can race with concurrent exec in multithreaded programs. The `pipe2` target list must stay accurate for supported libc/platform combinations.

## Test/Build Signals

Runtime tests should cover bidirectional ownership, read/write behavior, EOF after closing ends, close-on-exec flags, and fallback target behavior where `pipe2` is unavailable.
