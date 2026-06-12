# Research: sources/rust/library/coretests/tests/iter/adapters/fuse.rs

## Purpose
This file tests the `Iterator::fuse` adapter, which guarantees that once `None` is observed all later `next` calls also return `None`.

## Important APIs/Data Structures
The tests use `fuse`, `nth`, `last`, `count`, `fold`, and direct `next` calls. Custom iterator patterns exercise non-fused behavior.

## Control Flow
Tests wrap iterators that may produce values after a `None`, then consume them through several methods and assert that fused output stops permanently at the first `None`.

## Dependencies
The file depends on `core::iter::*`.

## Integration Points
It is included by `iter/adapters/mod.rs` and validates the adapter that upgrades weak iterator exhaustion behavior into a stronger fused contract.

## Risks
Risks include polling the inner iterator after exhaustion in methods that should respect fused state, or specialized methods bypassing the fuse guard.

## Test/Build Signals
Passing tests signal that `fuse` consistently enforces post-`None` termination across direct and folded consumers.
