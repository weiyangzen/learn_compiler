# Research: sources/rust/src/tools/compiletest/src/read2.rs

## Purpose
This file provides compiletest's subprocess output reader. It drains child stdout and stderr without deadlocking, caps very large streams, and reports whether either stream was truncated. It is copied from Cargo's `read2` implementation and adapted for compiletest's need to compare compiler output reliably.

## Important APIs/Data Structures
- `Truncated` is a small public enum used by callers such as `ProcRes` to know whether output comparison is trustworthy.
- `read2_abbreviated(child, filter_paths_from_len)` consumes a `Child`, closes stdin, reads both pipes, waits for exit, and returns `std::process::Output` plus `Truncated`.
- `ProcOutput` tracks either full bytes plus a filtered length, or an abbreviated head plus skipped byte count.
- `MAX_OUT_LEN` sets the 512 KiB comparison cap; `FILTERED_PATHS_PLACEHOLDER_LEN` prevents path filtering from allowing unbounded output.
- Platform-specific `imp::read2` modules provide Unix `poll`, Windows IOCP/overlapped pipe reads, and a simple sequential fallback for unsupported platforms.

## Control Flow
`read2_abbreviated` creates two `ProcOutput` accumulators, takes stdout/stderr from the child, and passes a callback into `imp::read2`. Each callback invocation extends the correct accumulator and clears the temporary read buffer. After both streams finish, it waits for child exit and converts accumulators into final bytes, adding truncation banners when needed.

On Unix, both pipes are set nonblocking and `poll` chooses readable descriptors until EOF. On Windows, the code registers both pipe handles with a completion port and repeatedly completes/read-submits overlapped operations. The fallback reads stdout fully, then stderr, which is simpler but can deadlock on platforms with bounded pipe buffers.

## Dependencies
The common layer depends on `std::io`, `std::process`, and path filter strings supplied by callers. Unix code depends on `libc`; Windows code depends on `miow` and `windows` APIs.

## Integration Points
`TestCx::compose_and_run`, `run_make`, and other compiletest subprocess paths call this through `TestCx::read2_abbreviated`. The path filter list usually contains source/build roots so path length differences do not cause environment-dependent truncation.

## Risks
- The unsafe Unix and Windows implementations have explicit FIXME comments around soundness contracts.
- Filtering subtracts path lengths from a rolling byte count; incorrect overlap handling could make truncation nondeterministic.
- Truncation avoids cutting whole-line JSON when possible, but if a huge line exceeds the limit, diagnostic comparison can still lose structure.
- The non-Unix/non-Windows fallback can deadlock if both streams fill simultaneously.

## Test/Build Signals
The companion `read2/tests.rs` file covers short output, long output truncation, filtered path accounting, and cross-extension filter matching. Runtime confidence also comes from compiletest itself: UI tests fail early when compiler output is truncated and comparison would be invalid.
