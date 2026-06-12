# Research: sources/rust/library/std/src/sys/pal/windows/futex.rs

## Purpose

This file implements Windows futex-style waiting and waking on top of `WaitOnAddress`, `WakeByAddressSingle`, and `WakeByAddressAll`. It supplies the low-level primitives used by std synchronization code on non-win7 Windows targets.

## Important APIs/Data Structures

Important aliases are `Futex = Atomic<u32>`, `Primitive = u32`, `SmallFutex = Atomic<u8>`, and `SmallPrimitive = u8`. Unsafe marker traits `Waitable` and `Futexable` connect primitive values to their atomic storage types. Public functions are `wait_on_address`, `wake_by_address_single`, `wake_by_address_all`, `futex_wait`, `futex_wake`, and `futex_wake_all`.

## Control Flow

`wait_on_address` converts an atomic reference and expected value to raw pointers, computes the value size, converts an optional `Duration` with `dur2timeout`, then calls the Windows wait API. `futex_wait` treats timeout as the only false result by checking `get_last_error`. Wake wrappers cast the atomic address and call the corresponding Windows wake API.

## Dependencies

The file depends on `core::sync::atomic` integer and pointer atomics, Windows PAL API bindings, `WinError::TIMEOUT`, `c` constants, and `dur2timeout` from the Windows PAL module.

## Integration Points

It is exported as `crate::sys::pal::windows::futex` and backs higher-level parking, mutex, condvar, and atomic wait implementations that need address-based blocking.

## Risks

The unsafe traits must only be implemented for atomics whose layout and value size match the compared value. Pointer handling normalizes through `Atomic<*mut T>`, so misuse could create ABI-size mismatches. Timeout conversion rounds to Windows millisecond semantics.

## Test/Build Signals

Build signals include non-win7 Windows compilation and availability of the synchronization imports. Runtime tests should cover wake-one, wake-all, timeout, spurious wake tolerance, and all supported primitive widths used by std synchronization.
