# Research: sources/rust/library/std/src/sys/time/sgx.rs

## Purpose
This file implements SGX time primitives using Fortanix usercalls' insecure time source. Both monotonic and wall-clock time are represented as `Duration`.

## Important APIs/Data Structures
`Instant(Duration)` and `SystemTime(Duration)` are copyable comparable wrappers. `UNIX_EPOCH` is zero duration. `SystemTime` exposes `MAX` as `Duration::MAX` and `MIN` as zero.

## Control Flow
`Instant::now()` and `SystemTime::now()` call `usercalls::insecure_time()`. Checked add/sub delegates to `Duration` arithmetic. `SystemTime::sub_time()` returns `Ok` or `Err` based on duration ordering.

## Dependencies
It depends on `crate::sys::pal::abi::usercalls` and `crate::time::Duration`.

## Integration Points
`sys/time/mod.rs` selects this for Fortanix SGX. The higher-level `std::time` facade receives the same API shape as other targets despite the backend using an insecure source.

## Risks
The name `insecure_time` signals that this is not a trusted enclave time source. `Instant` monotonicity depends on the usercall behavior rather than hardware guarantees.

## Test/Build Signals
SGX target builds and time arithmetic tests cover type shape. Runtime tests should treat actual clock trust and monotonicity as platform limitations.
