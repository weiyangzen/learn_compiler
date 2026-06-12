# Research: sources/rust/library/std/src/sys/backtrace.rs

## Purpose
Contains shared backtrace printing support for `std`, including global serialization, short/full formatting, filename display, and SGX image-base setup.

## Important APIs/Data Structures
Defines `MAX_NB_FRAMES`, `FULL_BACKTRACE_DEFAULT`, `BacktraceLock`, `lock()`, `BacktraceLock::print`, unsafe `_print_fmt`, `__rust_begin_short_backtrace`, `__rust_end_short_backtrace`, `output_filename`, and `set_image_base` variants.

## Control Flow
`lock` acquires a global `Mutex<()>`, ignoring poison. `print` skips real work during std tests, then formats via `_print_fmt` while the lock is held. `_print_fmt` optionally strips cwd for short paths, traces frames unsynchronized, resolves symbols, hides frames between begin/end markers in short mode, caps short backtraces, and prints omitted-frame notes.

## Dependencies
Depends on `backtrace_rs`, `BacktraceFmt`, `PrintFmt`, `env::current_dir`, `Mutex`, path/OS string conversion, and target-specific SGX memory APIs.

## Integration Points
Used by panic/backtrace output. The begin/end functions mark frames that should be removed from short backtraces.

## Risks
Unsynchronized trace/resolve requires the caller-held lock. Symbol-name filtering is string-based. Test mode intentionally avoids linking libbacktrace paths.

## Test/Build Signals
Build signals include `feature = "backtrace"`, `backtrace-trace-only`, target cfgs, and test cfg. Tests should cover `output_filename` and marker filtering where backtrace support is enabled.
