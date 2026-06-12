# Research: sources/rust/src/tools/clippy/clippy_lints/src/unused_io_amount.rs

## Purpose
This file implements Clippy's `UNUSED_IO_AMOUNT` correctness lint. It detects common cases where synchronous or asynchronous `read`, `read_vectored`, `write`, or `write_vectored` return values are discarded or pattern-matched without using the byte count, and directs users toward `read_exact`, `write_all`, or explicit partial-I/O handling.

## Important APIs/Data Structures
- `IoOp` classifies sync/async read/write calls and whether they are vectored.
- `UnusedIoAmount` is a late lint pass registered with `declare_lint_pass!`.
- `check_expr`, `should_lint`, and `check_io_mode` form the main detection pipeline.
- `non_consuming_ok_arm`, `non_consuming_err_arm`, and `is_ok_wild_or_dotdot_pattern` handle `Ok(_)`/`Err(_)` match and `if let` patterns.
- `emit_lint` emits operation-specific help and notes wildcard patterns that consumed only the `Result` wrapper.

## Control Flow
`check_block` skips trait implementations of `Read`, `Write`, and known async read/write extension traits, then checks semicolon statements plus final `if`/normal `match` expressions. Each candidate expression is peeled through nested matches, `?` desugaring, common `Result` method chains, and `.await` desugaring before `check_io_mode` confirms the callee trait. Match/if-let handling reports only when success arms ignore the byte count and error arms do not terminate or panic.

## Dependencies
The lint depends on Clippy utilities for diagnostics, panic macro detection, path matching, block peeling, and symbol constants. It uses rustc HIR, `LangItem::ResultOk/ResultErr/TryTraitBranch/IntoFutureIntoFuture`, trait diagnostic names, and Clippy path constants for Tokio and futures async I/O traits.

## Integration Points
The pass plugs into Clippy's late lint registry and type-checking results. It integrates with rustc trait diagnostics for std I/O and Clippy path matching for external async extension traits.

## Risks
The lint intentionally covers common patterns, not full data-flow analysis, so sophisticated byte-count handling can be missed. Peeling call chains such as `.ok()` or `.is_ok()` may become stale if new APIs are used to discard results. False positives are mitigated by skipping I/O trait implementations and guarded or terminating match arms.

## Test/Build Signals
Useful tests should cover sync and async reads/writes, vectored variants, `?`, `.await`, `if let Ok(_)`, normal matches with panicking error arms, and skipped trait impls. Build failures are likely around rustc HIR desugaring or diagnostic symbol/path changes.
