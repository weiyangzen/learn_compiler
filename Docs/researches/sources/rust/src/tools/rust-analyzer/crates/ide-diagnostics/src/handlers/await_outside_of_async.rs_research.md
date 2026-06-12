# Research: sources/rust/src/tools/rust-analyzer/crates/ide-diagnostics/src/handlers/await_outside_of_async.rs

## Purpose
This handler renders the diagnostic for using `.await` outside an async function, async closure, or async block.

## Important APIs/Data Structures
The main API is `await_outside_of_async`, which consumes `hir::AwaitOutsideOfAsync` and returns a stable `Diagnostic` with rustc hard error code `E0728`.

## Control Flow
The handler computes a narrowed display range by selecting the `await` token from the reported node. It formats the message with `d.location`, then constructs and stabilizes the diagnostic.

## Dependencies
It depends on `Diagnostic`, `DiagnosticsContext`, and `adjusted_display_range` from `ide-diagnostics`, plus HIR's diagnostic payload.

## Integration Points
The semantic decision is produced by HIR. This renderer integrates it into rust-analyzer's diagnostic pipeline and maps the diagnostic to the user-visible `.await` token.

## Risks
Range quality depends on the node having an `await_token`; fallback behavior comes from `adjusted_display_range`. Message accuracy depends on HIR's `location` string distinguishing functions, closures, and other contexts.

## Test/Build Signals
Tests cover await in non-async functions, async functions, closures, async blocks, and nested async/closure contexts.
