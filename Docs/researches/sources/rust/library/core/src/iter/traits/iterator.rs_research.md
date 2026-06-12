# Research: sources/rust/library/core/src/iter/traits/iterator.rs

## Purpose

`iterator.rs` defines the core `Iterator` lang item and most default iterator behavior exposed through `core::iter`. It provides the associated `Item` type, the required `next` method, default consumers, adapters, short-circuiting traversal, lexicographic comparison, sortedness checks, and forwarding behavior for `&mut I`.

## Important APIs and Data Structures

- `pub const trait Iterator` is the central trait, marked with `#[lang = "iterator"]`, `#[rustc_diagnostic_item = "Iterator"]`, and `#[must_use]`.
- Required API: `type Item` and `fn next(&mut self) -> Option<Self::Item>`.
- Size and positioning APIs include `size_hint`, `count`, `last`, `advance_by`, and `nth`.
- Adapter constructors include `step_by`, `chain`, `zip`, `intersperse`, `intersperse_with`, `map`, `filter`, `filter_map`, `enumerate`, `peekable`, `skip_while`, `take_while`, `map_while`, `skip`, `take`, `scan`, `flat_map`, `flatten`, `map_windows`, `fuse`, `inspect`, `by_ref`, `copied`, `cloned`, `cycle`, and `array_chunks`.
- Collection and splitting APIs include `collect`, unstable `try_collect`, unstable `collect_into`, `partition`, unstable `partition_in_place`, and unstable `is_partitioned`.
- Traversal and reduction APIs include `try_fold`, `try_for_each`, `fold`, `reduce`, unstable `try_reduce`, `all`, `any`, `find`, `find_map`, unstable `try_find`, `position`, `rposition`, `max`, `min`, `max_by_key`, `max_by`, `min_by_key`, and `min_by`.
- Ordering APIs include `cmp`, unstable `cmp_by`, `partial_cmp`, unstable `partial_cmp_by`, `eq`, unstable `eq_by`, `ne`, `lt`, `le`, `gt`, and `ge`.
- Internal helpers include `SpecIterEq`, `iter_compare`, `iter_eq`, `IteratorRefSpec`, and unsafe `__iterator_get_unchecked` for trusted random access specialization.

## Control Flow

Most default methods are built from `next`, `try_fold`, or `fold`. Simple consumers such as `count` and `last` consume the iterator through `fold`; search predicates use closures that return `ControlFlow` to stop early. `try_fold` is the default short-circuiting primitive, and methods such as `all`, `any`, `find`, `find_map`, `position`, and comparison helpers express early termination by breaking from `ControlFlow`.

Adapter methods primarily construct wrapper types from the surrounding `iter` module, preserving laziness until a consumer is called. Collection routes through `FromIterator::from_iter`, while `try_collect` borrows the iterator through `ByRefSized` and uses `try_process` to separate the outer `Try` effect from the target collection type.

Lexicographic comparisons share `iter_compare`, which advances both iterators pairwise, returns an ordering when lengths differ, and allows callers such as `cmp_by`, `partial_cmp_by`, and `eq_by` to short-circuit on custom comparison results. `SpecIterEq` specializes equality for two `TrustedLen` iterators by comparing size hints before iterating.

The `Iterator for &mut I` implementation forwards core methods to the underlying iterator. `IteratorRefSpec` specializes `fold` and `try_fold` for sized inner iterators so `&mut I` can delegate to the inner optimized implementation where possible.

## Dependencies

This file depends on iterator adapter and marker types from `super::super`, including `Map`, `Filter`, `Zip`, `Fuse`, `Flatten`, `ArrayChunks`, `TrustedRandomAccessNoCoerce`, and `try_process`. It depends on `TrustedLen` from the local marker traits, `array::iter_next_chunk`, `cmp::Ordering`, `marker::Destruct`, `num::NonZero`, and `ops::{Try, ControlFlow, FromResidual, Residual, ChangeOutputType}`.

Compiler integration depends on lang items, diagnostic items, staged stability attributes, const-trait attributes, specialization, and internal helper macros such as `impl_fold_via_try_fold!`.

## Integration Points

`Iterator` is re-exported by `iter/traits/mod.rs` and forms the base trait for `IntoIterator`, `ExactSizeIterator`, `DoubleEndedIterator`, `FusedIterator`, `TrustedLen`, and many adapter structs under `core::iter`. The file is also connected to compiler diagnostics and method resolution through lang and diagnostic attributes.

Collection APIs integrate with `FromIterator` and `Extend`; ordering APIs integrate with `Ord` and `PartialOrd`; arithmetic consumers integrate with `Sum` and `Product`; fallible APIs integrate with the `Try` trait family. Unsafe specialization hooks are consumed by trusted random access iterators and optimized equality paths.

## Risks

The `size_hint` contract is advisory for ordinary iterators but becomes safety-relevant when paired with unsafe marker traits such as `TrustedLen`; incorrect specialization can cause collection misallocation or unsafe consumers to trust invalid lengths. Short-circuit methods must preserve resumability of `&mut self` iterators after early exit. Overflow behavior in `count`, `position`, and `rposition` is explicitly observable and must match checked versus unchecked build behavior.

Changing default methods can affect every iterator in the ecosystem, including `no_std` code and compiler diagnostics. Methods using `Try`, `ControlFlow`, or specialization are especially sensitive because they encode residual conversion, early return semantics, and optimization behavior.

## Test and Build Signals

Relevant signals include a successful `core` build, rustdoc for iterator APIs, UI diagnostics for non-iterator types, and tests covering adapter laziness, consumers, short-circuit behavior, resumability after `try_fold`/`try_collect`, lexicographic ordering, `TrustedLen` specialization, and `&mut Iterator` forwarding. Feature-gated methods need compile-pass and compile-fail coverage under their unstable feature gates.
