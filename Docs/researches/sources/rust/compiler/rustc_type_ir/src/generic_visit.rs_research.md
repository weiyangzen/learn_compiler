# Research: sources/rust/compiler/rustc_type_ir/src/generic_visit.rs

## Purpose

`generic_visit.rs` defines a rust-analyzer-oriented visiting framework that must visit every field. Unlike `TypeVisitable`, it intentionally has no ignored fields because rust-analyzer uses this traversal for garbage collection, where a missed field can become a memory safety issue in its own arena model.

## Important APIs/Data Structures

- `GenericTypeVisitable<V>` exposes `generic_visit_with(&self, visitor: &mut V)`.
- Implementations cover references, tuples, `Option`, `Result`, `Arc`, `Box`, `Vec`, `ThinVec`, `SmallVec`, slices, `IndexVec`, hash maps/sets, index maps/sets, hash builders, `PhantomData`, and many scalar/newtype values.
- `trivial_impls!` declares no-op visitors for scalar or marker-like types.

## Control Flow

Container impls recursively invoke `generic_visit_with` on each contained value and, for map/set types, also visit the hasher. Trivial scalar impls do nothing. The trait is parameterized by the visitor type itself, allowing a type to attach behavior to specific visitors.

## Dependencies

The module depends on `Interner`, collection crates (`smallvec`, `thin_vec`, `indexmap`, `rustc_index`), and numerous type-IR scalar types re-exported from the crate. It is compiled only when the `nightly` feature is not active, as selected in `lib.rs`.

## Integration Points

Derive macros in type-IR data structures generate `GenericTypeVisitable` implementations against this trait. Rust-analyzer can use it to walk all references inside type IR, including fields that `TypeVisitable` may intentionally ignore for rustc performance or semantics.

## Risks

The biggest risk is accidentally making this traversal partial. Adding an ignored field or a no-op impl for a type that can own arena-relevant data would break rust-analyzer's assumptions. Map/set traversal also depends on accepting query-instability lint expectations for default hash collections.

## Test/Build Signals

Signals include rust-analyzer builds without the nightly feature, derive expansion failures for new structures, and GC-oriented tests that ensure all interner-owned references are discovered. Build failures in exhaustive trivial impl lists may also reveal missing scalar support.
