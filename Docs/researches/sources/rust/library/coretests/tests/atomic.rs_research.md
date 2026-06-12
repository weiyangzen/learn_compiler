# Research: sources/rust/library/coretests/tests/atomic.rs

## Purpose

Tests atomic primitive operations, illegal ordering panics, pointer atomics, static initialization, alignment, compare-exchange, arithmetic, bitwise, min/max, and const conversion.

## Important APIs and Data Structures

Important APIs are `AtomicBool`, integer atomic types, `AtomicPtr`, `Ordering::SeqCst`, compare-exchange methods, fetch operations, static atomics, and `Atomic*::from` const behavior.

## Control Flow

Tests run direct operation checks for bool, signed, unsigned, and pointer atomics; verify illegal runtime orderings panic with expected messages; inspect static initialization; check alignment; and validate compare-exchange success/failure behavior.

## Dependencies

Depends on `core::sync::atomic::*` and target cfg gates for operations missing on some ARM/compiler-builtins combinations.

## Integration Points

Part of coretests for atomic API correctness across supported targets.

## Risks

Target-specific cfg gates mean coverage differs by platform. Illegal-ordering tests depend on exact panic messages.

## Test and Build Signals

Test signals are passing atomic operation tests, expected panic tests, and cfg-gated pointer/min/max tests where enabled.
