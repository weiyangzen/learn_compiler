# Research: sources/rust/src/tools/miri/src/alloc_addresses/address_generator.rs

## Purpose

This module generates fresh absolute integer addresses for Miri allocations within a configured range. It guarantees non-overlap and unique base addresses, including for zero-sized allocations.

## Important APIs/Data Structures

- `align_addr(addr, align) -> u64` rounds up to the next aligned address.
- `AddressGenerator { next_base_addr, end }` tracks the next candidate address and upper bound.
- `new(Range<u64>)`, `get_remaining()`, and `generate(Size, Align, rng)` form the public API.

## Control Flow

`generate` draws a random slack in `0..16`, adds it to `next_base_addr`, aligns the result, then advances `next_base_addr` by the allocation size or one byte for zero-sized allocations. Checked arithmetic turns overflow into `AddressSpaceFull`, and the method errors if the resulting next address exceeds the configured range end.

## Dependencies

The module depends on `rand`, `rustc_abi::{Size, Align}`, and rustc interpreter error helpers `InterpResult`, `interp_ok`, `err_exhaust`, and `throw_exhaust`.

## Integration Points

`alloc_addresses/mod.rs` uses `AddressGenerator` when Miri is not in native-lib or GenMC mode. It pairs fresh generation with `ReusePool` to decide when freed addresses can be reused.

## Risks

Address arithmetic is intentionally strict; overflow must become interpreter exhaustion rather than wrapping. Random slack changes address layout and can expose alignment-sensitive bugs, so reproducible seeds matter for debugging. Unique zero-sized addresses are required for `alloc_id_from_addr` assumptions and function/vtable pointer distinguishability.

## Test/Build Signals

The file has a unit test for `align_addr`. Broader signals are Miri tests involving pointer-to-integer casts, allocation uniqueness, address exhaustion, and deterministic seeded runs.
