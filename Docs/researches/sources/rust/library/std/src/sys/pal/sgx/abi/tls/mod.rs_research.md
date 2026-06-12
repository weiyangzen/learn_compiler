# Research: sources/rust/library/std/src/sys/pal/sgx/abi/tls/mod.rs

## Purpose
Implements SGX thread-local storage keys, per-thread values, and destructor execution.

## Important APIs/Data Structures
Constants define 128 TLS keys and a bitset size. Static `TLS_KEY_IN_USE` tracks allocated keys, and `TLS_DESTRUCTOR` stores destructor function pointers. `Key` wraps a nonzero key ID. `Tls` stores per-key `Cell<*mut u8>` values, and `ActiveTls` runs destructors on drop.

## Control Flow
`Tls::activate` sets the assembly TLS pointer. `create` finds an unused bit, stores the destructor, clears the current thread value, and returns a nonzero key. `set` and `get` assert key validity and access the active TLS block. Dropping `ActiveTls` repeatedly runs destructors for non-null values until a full pass finds none.

## Dependencies
Depends on `sync_bitset`, assembly exports `get_tls_ptr`/`set_tls_ptr`, atomics, `Cell`, `NonZero`, and runtime assertion/abort macros.

## Integration Points
Activated by SGX `entry` for main and secondary threads. Used by higher TLS and thread-local destructor machinery.

## Risks
TLS is limited to 128 keys and aborts when exhausted. Destroying a key clears allocation but does not clear all per-thread values. Destructor iteration is not atomic and relies on key-use bitset consistency. `from_usize` unwraps nonzero input.

## Test/Build Signals
Runtime tests should cover key creation/exhaustion, set/get, destructor loops when destructors create new values, key destroy, and per-thread isolation. Unit-test linkage attributes ensure shared statics between std and tests.
