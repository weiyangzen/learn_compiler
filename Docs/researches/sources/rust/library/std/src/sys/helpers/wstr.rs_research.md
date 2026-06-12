# Research: sources/rust/library/std/src/sys/helpers/wstr.rs

## Purpose
Provides a safe iterator facade over a raw Windows null-terminated UTF-16 pointer (`LPWSTR`).

## Important APIs/Data Structures
Defines `WStrUnits<'a>` with `unsafe new`, `peek`, `advance_while`, and an `Iterator<Item = NonZero<u16>>` implementation. `NonNull` and `PhantomData` encode non-nullness and the borrowed lifetime.

## Control Flow
Construction rejects null pointers. Iteration reads the current code unit, stops on zero, and advances the raw pointer after yielding a non-zero unit. `advance_while` repeatedly peeks and advances while a predicate accepts units.

## Dependencies
Depends on `NonNull`, `NonZero<u16>`, `PhantomData`, and raw pointer reads.

## Integration Points
Used by Windows-specific parsers that need to scan OS-provided UTF-16 strings without copying and while distinguishing terminator from payload units.

## Risks
Risks are entirely in the unsafe contract: the input must be valid, live for the encoded lifetime, and properly NUL-terminated. A missing terminator would cause out-of-bounds reads.

## Test/Build Signals
Signals are Windows builds and tests of callers that parse wide strings; this file has no direct tests in the listed source set.
