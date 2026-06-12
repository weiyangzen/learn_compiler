# Research: sources/rust/library/core/src/clone.rs

## Purpose

`clone.rs` defines Rust's core `Clone` trait and the unstable cloning support that depends on it. It documents the semantic split between explicit cloning and implicit copying, exposes compiler built-in derive hooks, marks trivially clonable types for specialization, and introduces `CloneToUninit` for cloning sized and dynamically sized values into uninitialized storage.

## Important APIs and Data Structures

- `Clone` is the `#[lang = "clone"]` const trait with required `clone(&self) -> Self` and default `clone_from(&mut self, &Self)`.
- `TrivialClone` is an unsafe marker for types whose `Clone::clone` is exactly a bitwise copy; library specializations may rely on this for performance.
- `Clone` derive macro is compiler built-in and uses internal unstable helpers for copy/clone checks.
- `UseCloned` is an unstable marker for cheap clones used by ergonomic clone syntax, implemented here for primitive scalars.
- `AssertParamIsClone<T>` and `AssertParamIsCopy<T>` are hidden derive-internal assertion structs.
- `CloneToUninit` is an unsafe trait for cloning `Self`, including DSTs, into raw uninitialized memory.
- Built-in impls cover primitive scalar types, `!`, raw pointers, and shared references; `&mut T` has a negative `Clone` impl.

## Control Flow

Normal `Clone` dispatch calls the type's `clone` method, while `clone_from` defaults to replacing `*self` with `source.clone()` and can be overridden by allocation-owning types. The compiler treats `Clone::clone` specially for some generated MIR clone shims.

`CloneToUninit` routes sized `T: Clone` and `[T]` through the private `clone::uninit::CopySpec` specialization trait. If the element type is `TrivialClone`, the clone path can copy bytes directly; otherwise it clones elements one by one and relies on the helper module for panic cleanup. DST impls for `str`, `CStr`, and `ByteStr` delegate to their byte-slice representations while preserving metadata length.

Primitive `Clone` impls return `*self`, and their matching `TrivialClone` impls certify that specialization may use raw copying. Shared references clone by copying the reference value; mutable references intentionally do not implement `Clone`.

## Dependencies

This file imports `crate::marker::{Destruct, PointeeSized}` and its sibling `clone/uninit.rs`. It references `Copy`, `Sized`, `PhantomData`, `ffi::CStr`, `bstr::ByteStr`, and byte-slice APIs through delegated impls. Several APIs are compiler-facing through `#[lang]`, `#[rustc_diagnostic_item]`, `#[rustc_builtin_macro]`, const-trait attributes, and specialization marker attributes.

## Integration Points

`Clone` is used by derived impl generation, compiler clone shims, collections, smart pointers, and almost every generic API that duplicates values. `TrivialClone` feeds internal specialization such as slice cloning. `CloneToUninit` is designed for containers that allocate raw memory for DSTs, including `Box`, `Rc`, or similar owner types that need to clone trait objects or custom unsized tails into fresh storage.

## Risks

The unsafe contract of `TrivialClone` is critical: a wrong impl can let specialized code use bitwise copies where semantic cloning was required. `CloneToUninit` requires correct size, alignment, metadata, and panic behavior; callers must treat the destination as uninitialized on unwind. DST implementations must preserve pointer metadata and not forget trailing NUL or UTF-8 invariants. The `Clone` and equality/hash/order semantic expectations are logic requirements rather than memory-safety guarantees, so unsafe code must not rely on user impl correctness.

## Test/Build Signals

Useful signals include successful core/std builds with derive expansion, const-trait gates for `const_clone`, and compile tests for negative `&mut T: !Clone`. Documentation examples cover basic cloning, derived bounds, smart pointer sharing, and `CloneToUninit` custom DST usage. Runtime and Miri-style signals should exercise slice cloning into uninitialized memory, panic cleanup during element cloning, DST metadata preservation for `str`/`CStr`/`ByteStr`, and specialization paths for `TrivialClone`.
