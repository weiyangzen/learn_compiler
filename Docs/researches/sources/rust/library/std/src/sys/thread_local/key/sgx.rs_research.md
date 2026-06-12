# Research: sources/rust/library/std/src/sys/thread_local/key/sgx.rs

## Purpose
This file adapts Fortanix SGX ABI TLS support to std's generic key interface. It is a thin wrapper that maps std key operations onto `Tls` ABI calls.

## Important APIs/Data Structures
`pub type Key = usize` is the std-side key representation. The exported functions are `create`, `set`, `get`, and `destroy`. They convert between `usize` and `AbiKey` through `as_usize()` and `AbiKey::from_usize`.

## Control Flow
`create()` delegates to `Tls::create(dtor)` and returns a numeric key. `set`, `get`, and `destroy` reconstruct the ABI key and call the corresponding SGX TLS operation.

## Dependencies
The file depends on `crate::sys::pal::abi::tls::{Key as AbiKey, Tls}`. Destructor signatures follow the common `unsafe extern "C" fn(*mut u8)` key backend contract.

## Integration Points
`sys/thread_local/mod.rs` selects this backend for `all(target_vendor = "fortanix", target_env = "sgx")` and pairs it with the racy `LazyKey` implementation and key tests.

## Risks
All safety and lifecycle behavior is delegated to the SGX ABI implementation. Incorrect key conversion or ABI mismatch would corrupt TLS lookup or destructor behavior.

## Test/Build Signals
There are no direct tests in this wrapper. The shared key tests cover creation, per-thread storage, and destructor behavior when compiled for the SGX backend.
