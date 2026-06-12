# Research: sources/rust/library/core/src/iter/traits/collect.rs

## Purpose
This file defines the conversion and extension traits that connect iterators to collections: `FromIterator`, `IntoIterator`, and `Extend`. It also implements tuple-based collection extension and collection from iterators.

## Important APIs/data structures
- `FromIterator<A>` with `from_iter<T: IntoIterator<Item = A>>(iter: T) -> Self`.
- `IntoIterator` lang item with associated `Item`, `IntoIter`, and `into_iter`.
- Blanket `IntoIterator for I where I: Iterator`, returning the iterator itself.
- `Extend<A>` with required `extend`, optional `extend_one`, `extend_reserve`, and unsafe internal `extend_one_unchecked`.
- `default_extend` specialization uses `TrustedLen` to reserve and then call unchecked extension when the iterator length is exact.
- Tuple impl macros support `Extend` and `FromIterator` for tuples of collections up to arity 12.

## Control flow
`FromIterator` delegates construction to implementors. `IntoIterator` for iterators is identity. `Extend<()> for ()` consumes and drops unit items. Tuple `extend` splits each incoming tuple element into corresponding destination collections. `default_extend` first reserves the lower bound; when the iterator is `TrustedLen` with a finite exact upper bound, it uses `extend_one_unchecked` for each item after reserving.

## Dependencies
The file depends on `TrustedLen` from iterator marker traits. It also relies on specialization for `default_extend` and on compiler diagnostic attributes for improved user errors.

## Integration points
These traits are central to `collect`, `for` loops, collection extension, tuple unzip-style collection, and diagnostic messages when a type cannot be iterated or collected into. The `IntoIterator` trait is a lang item used directly by language syntax.

## Risks
`extend_one_unchecked` is unsafe for implementors and callers; it is only valid after correct reservation. Misreporting `TrustedLen` from an iterator can make this file's unchecked extension path unsound. Tuple macros must keep element indexes and type parameters aligned across arities. Diagnostics are public-facing and fragile.

## Test/build signals
Tests should include collection into custom `FromIterator` types, blanket `IntoIterator` identity, `for` loop compatibility, tuple `extend`/`collect` through arity boundaries, `TrustedLen` reservation paths, and UI diagnostics for invalid collection targets such as slices, arrays, `RangeTo`, strings, and scalar values.
