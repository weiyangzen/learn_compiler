# Research: sources/rust/library/std/src/sys/pipe/unsupported.rs

## Purpose

This file provides an unsupported pipe implementation for targets without anonymous pipe support while preserving expected type names and trait shapes.

## Important APIs/Data Structures

Important items are uninhabited `Pipe`, `pipe`, I/O-like methods on `Pipe`, `diverge`, `Debug`, and conditional Unix raw fd trait implementations.

## Control Flow

`pipe` returns `io::Error::UNSUPPORTED_PLATFORM`. Methods on `Pipe` are unreachable because `Pipe` is uninhabited and evaluate `self.0`.

## Dependencies

The file depends on `fmt`, `io`, `BorrowedCursor`, `IoSlice`, `IoSliceMut`, and conditional raw fd traits for Unix-like unsupported targets.

## Integration Points

`sys/pipe/mod.rs` selects this module for unsupported targets. Process modules can still type-check conversions involving `ChildPipe` while actual pipe creation is unavailable.

## Risks

Trait implementations on an uninhabited type exist only for type compatibility; constructing one would panic in `FromRawFd` or be impossible. Callers must not expect any real I/O behavior.

## Test/Build Signals

Build signals are unsupported target compilation. Tests should verify `pipe` returns unsupported and that type-level conversions compile where required without constructing usable pipes.
