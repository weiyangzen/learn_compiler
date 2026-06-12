# Research: sources/rust/src/tools/miri/src/shims/unix/android/foreign_items.rs

## Purpose
This file implements Android-specific Unix foreign item dispatch. It handles Android symbol names and routes file, epoll, eventfd, errno, thread ID, syscall, and `prctl` shims to shared Unix or Linux-like implementations.

## Important APIs/Data Structures
`is_dyn_sym` marks `gettid` as a dynamic symbol. The `EvalContextExt` trait exposes `emulate_foreign_item_inner`, matching Android-specific link names and returning `EmulateItemResult`.

## Control Flow
The dispatcher validates signatures, reads operands, delegates to shared helpers, writes scalar results, or lets complex helpers write the destination directly. It supports `stat`, `lstat`, `pread64`, `pwrite64`, `lseek64`, `ftruncate64`, `epoll_create1`, `epoll_ctl`, `epoll_wait`, `eventfd`, `__errno`, `gettid`, `syscall`, and `prctl`. Unknown symbols return `NotSupported`.

## Dependencies
The file depends on shared Unix filesystem helpers, Linux-like epoll/eventfd/syscall helpers, Unix environment error helpers, Android `thread::prctl`, and shim signature checking.

## Integration Points
The top-level Unix/platform foreign dispatcher calls this for Android targets. Dynamic symbol handling lets `gettid` be invoked through dynamic lookup paths.

## Risks
Several file-related shims are marked as lacking direct tests. Android-specific ABI and type differences are handled through strict signatures for 64-bit offset calls; mismatches surface as UB. The `__errno` symbol returns the thread-local last-error pointer.

## Test/Build Signals
Tests should cover Android target dispatch for 64-bit file functions, errno pointer behavior, `gettid` dynamic symbol lookup, epoll/eventfd behavior, `syscall` routing, `prctl` name operations, and unsupported symbol fallback.
