# Research: sources/rust/src/tools/miri/src/shims/unix/macos/foreign_items.rs

## Purpose

This file is the macOS-specific foreign item router for Miri. It maps Darwin symbol names, including suffixed libc symbols and dynamically looked-up synchronization APIs, onto shared Unix shims or macOS-only implementations.

## Important APIs and Data Structures

- `is_dyn_sym(name)` identifies macOS 11 synchronization functions that std may resolve dynamically: `os_sync_wait_on_address*` and `os_sync_wake_by_address_*`.
- `EvalContextExt::emulate_foreign_item_inner` handles target symbols and returns either `NeedsReturn` or `NotSupported`.
- File APIs include `close$NOCANCEL`, `stat$INODE64`, `lstat$INODE64`, `fstat$INODE64`, `opendir$INODE64`, `readdir_r$INODE64`, and `realpath$DARWIN_EXTSN`.
- macOS-specific APIs include `__error`, `_NSGetEnviron`, `CCRandomGenerateBytes`, Mach time calls, `_NSGetArgc`, `_NSGetArgv`, `_NSGetExecutablePath`, `_tlv_atexit`, stack queries, thread naming/id helpers, `os_unfair_lock_*`, `os_sync_*`, and `pthread_cond_timedwait_relative_np`.

## Control Flow

The router validates each recognized symbol with the expected C ABI, delegates most functionality to shared Unix helpers, and writes the result to `dest` when the C function returns a value. Environment and argument access return pointers stored in machine initialization state. Random generation fills a caller buffer and returns `kCCSuccess`. `_NSGetExecutablePath` checks isolation, writes the host executable path into the caller's buffer, and reports the required size if too small. Thread naming adapts shared `pthread_setname_np` and `pthread_getname_np` helpers to Darwin's truncation and error-code rules. The synchronization branches convert the foreign item spelling into calls in `macos/sync.rs`, using `MacOsFutexTimeout` to distinguish no-timeout, absolute-deadline, and relative-timeout waits.

## Dependencies

The file depends on shared Unix shims imported through `crate::shims::unix::*`, macOS synchronization helpers, libc constant evaluation, Miri TLS destructor registration, path and C-string writers, Mach time helpers, and thread id/name helpers. It also relies on machine state for argv/argc, environment, stack bounds, isolation mode, and current span metadata.

## Integration Points

It is selected by the cross-platform foreign item layer for macOS targets. The file bridges Darwin libc naming conventions to common Unix modules for files, directories, environment, time, threading, and synchronization. It also exposes dynamic symbol knowledge for std's weak/dynamic lookup path.

## Risks

Several branches are marked as lacking direct tests and may only be covered indirectly through std initialization. Host-derived values such as `current_exe` can diverge from a real target process. `_tlv_atexit` and stack queries depend on machine initialization invariants. macOS thread-name semantics differ from other Unix targets, so shared helpers must be called with the right maximum length and truncation policy. The `confstr` stub intentionally returns `EINVAL` and only exists to get pre-main std code through interpretation.

## Test and Build Signals

Build signals are successful macOS-target Miri builds with all shared Unix extension traits imported. Runtime signals include std startup on macOS, random byte generation via CommonCrypto, thread name set/get behavior, `_NSGetExecutablePath` buffer-size behavior, TLS destructor tests, macOS futex/unfair-lock tests, and absence of unexpected `NotSupported` for known Darwin suffixed symbols.
