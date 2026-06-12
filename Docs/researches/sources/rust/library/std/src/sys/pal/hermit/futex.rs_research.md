# Research: sources/rust/library/std/src/sys/pal/hermit/futex.rs

## Purpose
Implements Hermit futex primitives used by standard synchronization internals.

## Important APIs/Data Structures
`Futex` and `SmallFutex` are atomic `u32` aliases. `Primitive` and `SmallPrimitive` are the underlying integer types. Public functions are `futex_wait`, `futex_wake`, and `futex_wake_all`.

## Control Flow
`futex_wait` converts an optional `Duration` to a Hermit relative `timespec`, treating conversion overflow as an infinite timeout, then calls `hermit_abi::futex_wait`. It returns `false` only for timeout. Wake functions call `hermit_abi::futex_wake` for one waiter or `i32::MAX` waiters.

## Dependencies
Depends on Hermit ABI futex functions/constants, `Atomic<u32>`, `Duration`, and null pointer handling.

## Integration Points
Re-exported through the Hermit PAL module and used by std synchronization primitives on Hermit.

## Risks
The return value maps all non-timeout results to `true`, including potential errors other than timeout. Duration conversion overflow silently becomes an infinite wait. Correctness depends on Hermit ABI matching the expected futex pointer and timeout semantics.

## Test/Build Signals
Build for Hermit validates ABI names and type sizes. Runtime synchronization tests should cover wait/wake, wake-all, timeouts, and overflow-duration behavior.
