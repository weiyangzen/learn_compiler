# Research: sources/rust/src/tools/rust-analyzer/crates/rust-analyzer/src/cli/progress_report.rs

## Purpose
This file implements a simple single-threaded ASCII progress reporter used by batch CLI commands.

## Important APIs/Data Structures
`ProgressReport<'a>` stores current progress value, last rendered text, hidden flag, total length, current position, and an optional message closure. Public methods include `new`, `hidden`, `set_message`, `println`, `inc`, `finish_and_clear`, and `tick`.

## Control Flow
Visible progress updates compute a percentage and message, then `update_text` writes only the differing suffix and backspaces/clears overlap from the previous render. `println` clears the current progress line before printing a message and then redraws. Hidden reporters turn operations into no-ops.

## Dependencies
It depends only on standard I/O and formatting APIs.

## Integration Points
Analysis, diagnostics, unresolved-reference, and benchmark commands use this helper to show progress without pulling in a full progress-bar dependency.

## Risks
The diffing logic mixes byte lengths and character iteration, which can behave oddly for wide or combining Unicode characters. It writes to stdout directly, so commands that also use stdout for machine-readable output usually hide progress.

## Test/Build Signals
There are no local tests. Runtime signals are visible progress text and successful clearing of the line at command completion.
