# Research: sources/rust/library/coretests/tests/convert.rs

## Purpose

Tests basic conversion trait relationships for `Into`, `From`, `TryInto`, and `TryFrom`.

## Important APIs and Data Structures

Important APIs are primitive `From`/`Into` conversions and `into` as a `try_into` source path.

## Control Flow

The tests perform representative conversions and assert that infallible conversions can be used through try-conversion style APIs where expected.

## Dependencies

Depends on standard conversion traits from the prelude/core.

## Integration Points

Part of coretests for generic conversion trait behavior.

## Risks

Coverage is small and checks trait wiring rather than exhaustive conversion matrices.

## Test and Build Signals

Test signal is passing conversion assertions for the two test functions.
