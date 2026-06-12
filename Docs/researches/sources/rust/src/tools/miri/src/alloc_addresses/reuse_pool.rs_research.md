# Research: sources/rust/src/tools/miri/src/alloc_addresses/reuse_pool.rs

## Purpose

This module manages reusable freed addresses for Miri's synthetic address space. It probabilistically reuses addresses with matching size/alignment to expose bugs such as ABA issues while preserving synchronization information across threads.

## Important APIs/Data Structures

- `ReusePool` stores reuse rates and a vector of alignment-indexed subpools.
- Each pool item is `(addr, Size, ThreadId, VClock)`.
- `MAX_POOL_SIZE = 64` bounds each alignment subpool.
- `address_space_shortage` raises intra-thread reuse to 100% when address space is running low and reuse is enabled.
- `add_addr` donates a freed address.
- `take_addr` attempts to retrieve a matching reusable address.

## Control Flow

`add_addr` ignores stack addresses and probabilistically decides whether to remember an address. It stores the donor thread's vector clock and inserts by `(size, thread)` order, replacing an element if the subpool is full. `take_addr` similarly skips stack addresses and samples whether to attempt reuse, then optionally allows cross-thread reuse, finds matching-size entries in the appropriate alignment subpool, picks one randomly, removes it, and returns an optional synchronization clock when the donor thread differs.

## Dependencies

The module depends on `rand`, `rustc_abi::{Size, Align}`, Miri `MemoryKind`, `MiriConfig`, `ThreadId`, and concurrency `VClock`.

## Integration Points

`alloc_addresses/mod.rs` calls `take_addr` during new address assignment and `add_addr` when allocations are freed. If a cross-thread address is reused, Miri acquires the saved vector clock to preserve data-race synchronization semantics.

## Risks

The pool is sorted by size/thread within alignment buckets; search and insertion must preserve that invariant. Reusing addresses too aggressively can mask address-exhaustion issues or change test reproducibility, while too little reuse can miss classes of bugs. Cross-thread reuse requires correct vector-clock transfer.

## Test/Build Signals

Signals include tests with `-Zmiri-address-reuse-rate`, `-Zmiri-address-reuse-cross-thread-rate`, deterministic concurrency mode, and concurrency/data-race tests sensitive to reuse ordering.
