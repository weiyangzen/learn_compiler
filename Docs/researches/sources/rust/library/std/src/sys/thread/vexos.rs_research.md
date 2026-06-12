# Research: sources/rust/library/std/src/sys/thread/vexos.rs

## Purpose
`thread/vexos.rs` provides sleep and yield operations for VexOS while thread creation and other capabilities come from unsupported stubs. It is a narrow timing/scheduler backend.

## Important APIs/Data Structures
- Free functions `yield_now`, `sleep(Duration)`, and `sleep_until(Instant)`.
- Uses `Duration` and `Instant` from `crate::time`.

## Control Flow
`yield_now` delegates to the VexOS scheduler. `sleep` blocks for a relative duration through VexOS timing support. `sleep_until` computes or delegates an absolute deadline sleep using `Instant`.

## Dependencies
- VexOS platform timing/scheduling APIs through the surrounding sys layer.
- `Duration` and `Instant`.

## Integration Points
- Selected by `thread/mod.rs` for `target_os = "vexos"` for sleep/yield operations.
- Thread spawning, naming, current ID, and parallelism use `unsupported.rs`.

## Risks
- Sleep-until correctness depends on the same clock backing `Instant`.
- Unsupported thread creation means this file must not be mistaken for a complete threading backend.

## Test/Build Signals
- VexOS builds should verify sleep, sleep-until, and yield symbols.
- Timing tests should check sleep does not return before the requested deadline.
