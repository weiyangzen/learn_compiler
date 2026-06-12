# Research: sources/rust/library/std/src/sys/pal/sgx/thread_parking.rs

## Purpose
This file implements SGX thread parking and unparking using Fortanix SGX event usercalls. It provides the platform-specific backing for `thread::park` style behavior.

## Important APIs and Data Structures
`ThreadId` is an alias for `fortanix_sgx_abi::Tcs`. The module re-exports `current` from SGX ABI thread support. The public functions are `park`, `park_timeout`, and `unpark`.

## Control Flow
`park` waits indefinitely for the `EV_UNPARK` event. `park_timeout` converts a Rust `Duration` to nanoseconds, saturating below `WAIT_INDEFINITE`, then waits for the same event. Timeout and would-block errors are accepted; other errors panic through `unwrap` or assertion behavior. `unpark` sends `EV_UNPARK` to a specific TCS and ignores any send error.

## Dependencies
The file depends on `fortanix_sgx_abi::{EV_UNPARK, WAIT_INDEFINITE}`, `super::abi::usercalls`, `crate::io`, and `crate::time::Duration`.

## Integration Points
This module is exported by the SGX platform facade and is used by standard thread parking machinery for SGX targets.

## Risks
The implementation assumes the untrusted runner honors event delivery enough for thread parking to progress. `unpark` drops errors, which is typical for wake operations but can obscure runtime delivery failures. Timeout accuracy is not security-relevant in the SGX model and should not be relied upon.

## Test and Build Signals
No direct tests are present. Behavior is covered indirectly by SGX thread and synchronization tests that rely on parking.
