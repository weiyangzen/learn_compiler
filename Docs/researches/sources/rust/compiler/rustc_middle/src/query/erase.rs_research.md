# Research: sources/rust/compiler/rustc_middle/src/query/erase.rs

## Purpose

This file implements type-erased storage for query values to reduce compiler code size and compile time. It keeps the type system aware that `Erased<T>` and `Erased<U>` are distinct while allowing codegen to share storage shapes for many query value types.

## Important APIs/data structures

- `Erasable` maps a copyable value type to a fixed-size `Storage` type.
- `ErasedData<Storage>` wraps `MaybeUninit<Storage>` and suppresses incorrect auto traits with `PhantomData<NoAutoTraits>`.
- `Erased<T>` is an opaque type alias over `ErasedData<impl Copy>`.
- `erase_val` transmutes `T` into erased storage after a compile-time size check.
- `restore_val` transmutes erased storage back to `T`.
- Numerous `Erasable` implementations cover references, options, results, type-system values, MIR/trait/codegen values, and primitive query results.

## Control flow

Macro-generated query code converts provider results to normal query values, then calls `erase_val` before caching. Query accessors restore values with `restore_val` after cache lookup or execution. The storage type is selected by the `Erasable` impl, usually a byte array sized to the concrete value or a pointer-sized shape for references.

## Dependencies

This module depends on rustc type, MIR, THIR, trait, mono, token stream, and diagnostic types because it must list every query value shape that can be erased. It also depends on `DynSend` and `DynSync` to justify unsafe send/sync behavior for erased data.

## Integration points

`query/plumbing.rs` uses `Erased<Value<'tcx>>` as the cached value type for every generated query. `query/inner.rs` restores erased values for `ensure_result` and normal access. `queries.rs` additions that introduce new result shapes may require a matching `Erasable` implementation here.

## Risks

The unsafe transmutes rely on exact size equality and on all construction going through `erase_val`. Missing or wrong `Erasable::Storage` sizes would be unsound, although the const size check catches mismatches. Adding a query result type without an `Erasable` impl causes compile errors. Auto-trait behavior is deliberately controlled and should not be simplified casually.

## Test/build signals

Compiler builds are the main signal because generated query caches instantiate `Erased<Value>` for all query result types. Miri-style or debug assertions would be relevant for unsafe changes, but this file is primarily validated by type checking, size checks, and broad rustc test suites.
