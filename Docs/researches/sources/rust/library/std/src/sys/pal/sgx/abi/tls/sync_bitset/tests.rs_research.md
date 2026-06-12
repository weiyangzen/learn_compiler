# Research: sources/rust/library/std/src/sys/pal/sgx/abi/tls/sync_bitset/tests.rs

## Purpose
Tests SGX TLS `SyncBitset` iteration and basic mutation operations.

## Important APIs/Data Structures
Uses `SyncBitset`, `SYNC_BITSET_INIT`, `AtomicUsize`, `iter`, `get`, `set`, and `clear`.

## Control Flow
`test_data` constructs a bitset from two words, asserts collected set indices, and checks `get` for each expected index. `iter` covers low bits, high boundary bits, and empty sets. `set_get_clear` claims one bit, checks it, clears it, and checks it again.

## Dependencies
Depends on the parent `sync_bitset.rs` module.

## Integration Points
Validates the allocation bitset used by SGX TLS key creation and destructor iteration.

## Risks
Tests are single-threaded and do not exercise concurrent `set` races or non-atomic iterator behavior. They assume 64-bit word layout.

## Test/Build Signals
These tests should run in std unit-test configurations that include SGX TLS code.
