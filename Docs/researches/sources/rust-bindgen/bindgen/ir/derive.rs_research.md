# Research: sources/rust-bindgen/bindgen/ir/derive.rs

## Purpose
`derive.rs` defines the small trait surface used to ask whether IR entities can derive Rust traits. It also defines a lattice-like result type for analyses that need to distinguish fully derivable items from items that need manual implementations.

## Important APIs/data structures
- Traits: `CanDeriveDebug`, `CanDeriveCopy`, `CanDeriveDefault`, `CanDeriveHash`, `CanDerivePartialEq`, `CanDerivePartialOrd`, `CanDeriveEq`, and `CanDeriveOrd`.
- Each trait exposes one method taking `&BindgenContext`, allowing implementations to either compute local trivial answers or query context analysis results.
- `CanDerive` has ordered states `Yes`, `Manually`, and `No`.
- `CanDerive::join`, `BitOr`, and `BitOrAssign` combine results by taking the least upper bound via enum ordering.

## Control flow
- Analysis code and item/type implementations use the traits to abstract over "can derive this Rust trait?" checks.
- Context-level blanket implementations for IDs query precomputed analysis caches and user options.
- `CanDerive` values accumulate through graph analyses; `Yes | Manually` yields `Manually`, and any join with `No` yields `No`.

## Dependencies
The file depends only on `BindgenContext`, `std::cmp`, and `std::ops`. Higher-level analysis dependencies flow into this file rather than out of it.

## Integration points
- `context.rs` implements these traits for ID-like values and uses `CanDerive` in derive analysis lookup maps.
- `item.rs`, `ty.rs`, `comp.rs`, and analysis modules implement or consume these traits for item kinds and type graphs.
- Codegen derives or skips traits based on these trait results.

## Risks
- The enum order is semantic: changing variant ordering changes `join`.
- The file documents a distinction between trivial and normal implementations; recursive calls from the wrong implementation can create analysis cycles.
- `Manually` is meaningful for large arrays and similar cases; treating it as simply `false` would lose possible manual trait generation.

## Test/build signals
- There are no local tests in this file.
- Compile-time signals come from trait implementors and `BitOr` usage.
- Runtime correctness is indirectly tested by generated bindings that derive or manually implement traits as expected for structs, arrays, enums, and blocklisted types.
