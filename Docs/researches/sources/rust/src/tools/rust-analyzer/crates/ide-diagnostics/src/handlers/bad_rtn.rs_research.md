# Research: sources/rust/src/tools/rust-analyzer/crates/ide-diagnostics/src/handlers/bad_rtn.rs

## Purpose
This file renders diagnostics for Return Type Notation written in syntactic or semantic positions where rust-analyzer/rustc does not allow it yet.

## Important APIs/Data Structures
`bad_rtn` maps `hir::BadRtn` into a stable `Diagnostic` using `DiagnosticCode::Ra("bad-rtn", Severity::Error)`.

## Control Flow
The handler directly wraps the HIR syntax pointer `d.rtn` with a fixed message and error severity. There are no fixes.

## Dependencies
It depends on `ide_db::Severity`, diagnostic construction helpers, and the HIR `BadRtn` payload.

## Integration Points
HIR identifies invalid RTN usage; this file supplies the IDE-facing diagnostic code, range, and message.

## Risks
The diagnostic is RA-specific rather than a rustc error code, so parity with rustc diagnostics may need revisiting as RTN support evolves.

## Test/Build Signals
Tests cover RTN-like syntax in `Fn(..)` bounds and an invalid `module(..)::Type` where-clause path.
