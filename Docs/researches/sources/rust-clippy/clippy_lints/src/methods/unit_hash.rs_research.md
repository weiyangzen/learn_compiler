# Research: sources/rust-clippy/clippy_lints/src/methods/unit_hash.rs

## Purpose
Detects hashing the unit value, which has no meaningful data content.

## Important APIs/Data Structures
The entry point is `pub(super) fn check`, receiving the hash call, receiver, and hasher argument.

## Control Flow
The check determines whether the receiver is unit and the method is the relevant hash operation. It emits a diagnostic explaining that hashing unit is suspicious.

## Dependencies
Uses HIR expressions, type inspection, diagnostics with notes, and source span data.

## Integration Points
Emits `UNIT_HASH` for candidate hash method calls selected by the parent methods lint.

## Risks
Hashing unit may be intentional in generic code, so diagnostics should avoid claiming a guaranteed semantic bug.

## Test/Build Signals
Tests should cover direct `().hash`, generic unit values, non-unit receivers, and macro-generated code.
