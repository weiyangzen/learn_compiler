# Research: sources/rust/src/tools/run-make-support/src/command.rs

## Purpose
This module provides a safer `std::process::Command` wrapper for run-make tests. It enforces that constructed commands are executed exactly once and offers assertion helpers over completed output.

## Important APIs/Data Structures
`Command` wraps `StdCommand`, optional stdin/stdout/stderr configs, an optional stdin buffer, contextual error text, a `DropBomb`, and an execution flag. `CompletedProcess` wraps `Output` and exposes stdout/stderr/status plus assertion methods.

## Control Flow
`Command::new` arms a drop bomb. Builder methods add args, env vars, current directory, stdio, context, and optional Unix auxiliary fd remapping. `run`, `run_fail`, and `run_unchecked` defuse the bomb, configure stdio defaults, spawn or output the process, and optionally assert success/failure. `CompletedProcess` methods decode output and delegate content checks to assertion helpers.

## Dependencies
It depends on `build_helper::drop_bomb::DropBomb`, std process APIs, Unix `CommandExt`/fd APIs when enabled, and crate utilities/assertions for failed-output reporting.

## Integration Points
All external tool wrappers in `external_deps`, `run.rs`, `rustc.rs`, and `rustdoc.rs` embed or return this `Command`. The common-helper macro delegates execution methods to it.

## Risks
Execution-once semantics are runtime-enforced and can surprise callers who keep mutable references after execution. `set_aux_fd` is intentionally cautious but still has fd-overlap hazards documented in the source. Output is captured by default, which can buffer large outputs in memory.

## Test/Build Signals
The primary signal is panicking on unexecuted or double-executed commands and detailed failed-output diagnostics via `handle_failed_output`. Downstream tests exercise command wrappers extensively.
