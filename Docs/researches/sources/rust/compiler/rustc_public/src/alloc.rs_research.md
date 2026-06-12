# Research: sources/rust/compiler/rustc_public/src/alloc.rs

## Purpose
This internal module converts rustc constant allocation values into stable `rustc_public` `Allocation` values while delegating layout-sensitive work to `rustc_public_bridge::alloc`.

## Important APIs/data structures
`new_empty_allocation` builds a zero-byte immutable allocation with an ABI alignment. `new_allocation` is the panic-on-failure wrapper. `try_new_allocation` handles `ConstValue::Scalar`, `ZeroSized`, `Slice`, and `Indirect`. `allocation_filter` exposes bridge filtering over an `AllocRange`.

## Control flow
`try_new_allocation` first computes a type layout through the bridge, then dispatches by `ConstValue`. Scalars and slices use bridge constructors and stable conversion. Zero-sized values become empty allocations. Indirect values fetch the backing allocation and filter it to the type layout range.

## Dependencies
The module depends on rustc internal `ConstValue`, `Align`, `AllocRange`, bridge allocation helpers, bridge tables/context, `BridgeTys`, stable conversion traits, and stable `Allocation`, `ProvenanceMap`, and `Mutability`.

## Integration points
Compiler interface constant evaluation paths use this module when turning internal evaluated constants and statics into stable allocation data. It is intentionally not a public API because it requires rustc internal types.

## Risks
Incorrect layout or range selection can expose wrong bytes or provenance. `new_allocation` panics on conversion failure, so callers should use `try_new_allocation` where errors are expected. ConstValue variants or allocation semantics may drift with rustc internals.

## Test/build signals
Builds catch `ConstValue` variant and bridge API changes. Tests should cover scalar, ZST, slice, indirect, alignment, provenance, and mutability conversions through public constant/static evaluation APIs.
