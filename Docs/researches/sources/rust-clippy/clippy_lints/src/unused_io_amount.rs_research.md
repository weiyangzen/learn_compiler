# Research: sources/rust-clippy/clippy_lints/src/unused_io_amount.rs

## Purpose
Implements the `UNUSED_IO_AMOUNT` correctness lint, which detects `Read::read`, `Write::write`, vectored variants, and async read/write calls whose returned byte count is ignored or only pattern-discarded.

## Important APIs/Data Structures
`UnusedIoAmount` is a `LateLintPass` declared by `declare_lint_pass!`. The local `IoOp` enum records sync versus async and read versus write operations plus whether the call is vectored. Helpers include `check_expr`, `should_lint`, `check_io_mode`, `non_consuming_ok_arm`, `non_consuming_err_arm`, and `emit_lint`.

## Control Flow
`check_block` skips trait implementations for IO traits, then inspects semicolon statements and final `if` or normal `match` expressions. `should_lint` peels match, try, call-chain, and await desugarings before `check_io_mode` resolves the method's trait. `check_expr` treats `if let Ok(_)` and two-arm `match` patterns as ignored amounts and emits targeted notes for wildcard `Ok` patterns.

## Dependencies
Depends on `clippy_utils` diagnostics, macro detection, result-resolution helpers, path tables for Tokio/Futures async traits, HIR pattern/expression nodes, rustc diagnostic names, lang items, and span APIs.

## Integration Points
Registered in Clippy's lint registry as a correctness pass and integrated through rustc late HIR traversal. It shares async trait path knowledge with `clippy_utils::paths` and suppresses itself inside implementations of the traits being checked.

## Risks
The file explicitly handles only common forms, so more complex control flow or result consumption can be missed. False positives are controlled by skipping guards, panic/unreachable branches, trait implementations, and expansion-heavy contexts, but changes in async desugarings or IO extension trait names can break detection.

## Test/Build Signals
Relevant signals are Clippy UI tests covering unused read/write amounts, `Ok(_)` and `Err(_)` matches, try/await/call-chain peeling, vectored operations, and async Tokio/Futures cases. Build coverage comes from `cargo test` or Clippy UI suites that compile this late lint against current rustc HIR APIs.
