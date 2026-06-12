# Research: sources/rust/compiler/rustc_metadata/src/rmeta/parameterized.rs

## Purpose

This file defines `ParameterizedOverTcx`, the trait that maps metadata types stored with `'static` lifetimes into equivalent types parameterized by the active compiler session lifetime `'tcx`.

The metadata format stores many type-system and MIR values as `'static` shapes in `CrateRoot` and `LazyTables`, but decoding them for use in `TyCtxt` must produce values tied to the current interner lifetime. This trait is the type-level bridge used by lazy decoding.

## Important APIs and data structures

`pub(crate) trait ParameterizedOverTcx: 'static { type Value<'tcx>; }` is the central API. For a metadata type `T`, `T::Value<'tcx>` is the decoded form used in the current context.

Container impls preserve structure while remapping contained values: `Option<T>`, `(A, B)`, `Vec<T>`, `IndexVec<I, T>`, `UnordMap<I, T>`, `Binder<'static, T>`, `EarlyBinder<'static, T>`, `LazyValue<T>`, and `LazyArray<T>`.

`trivially_parameterized_over_tcx!` lists metadata types whose decoded form is identical for all `'tcx`. This includes primitives, strings, metadata structs, many HIR/session/span types, table payload helper structs, and several middle-layer values that do not themselves carry the interner lifetime.

`parameterized_over_tcx!` lists lifetime-parameterized types whose `'static` metadata form maps directly to the same type at `'tcx`, including `DefPathHashMapRef`, `ExportedSymbol`, MIR bodies/layouts/allocations, and core type-system values such as `Ty`, `Const`, `Clause`, `GenericPredicates`, `FnSig`, `TraitRef`, and `ImplTraitHeader`.

## Control flow

The trait is used by `decoder.rs` in `LazyValue<T>::decode` and `LazyArray<T>::decode`. A lazy metadata handle over `T` decodes to `T::Value<'tcx>` provided that the target value implements `Decodable` for the selected metadata decode context.

When a lazy table entry in `mod.rs` stores a `'static` type such as `LazyValue<ty::EarlyBinder<'static, Ty<'static>>>`, this trait tells the compiler that decoding produces `ty::EarlyBinder<'tcx, Ty<'tcx>>`.

The macros avoid hand-writing dozens of repetitive impls and keep the lifetime mapping explicit in one place.

## Dependencies

The file depends on common containers from `rustc_index`, `rustc_data_structures::unord`, `rustc_middle::ty::{Binder, EarlyBinder}`, `rustc_span::Symbol`, and local lazy metadata handles from `crate::rmeta`.

It references many metadata payload types from `crate::rmeta`, `rustc_hir`, `rustc_middle`, `rustc_session`, and `rustc_span`. These references are type-level only; the file contains no runtime decoding logic.

## Integration points

`mod.rs` reexports `ParameterizedOverTcx` for use by `encoder.rs` and `decoder.rs`.

`encoder.rs` constrains `EncodeContext::lazy` and `lazy_array` with `T: ParameterizedOverTcx` and encodes `T::Value<'tcx>` payloads as metadata handles of type `T`.

`decoder.rs` constrains lazy decoding with `T: ParameterizedOverTcx`, returning the mapped `T::Value<'tcx>` and allowing metadata tables to be declared once in `'static` form.

Any new table payload in `mod.rs` that contains lifetime-parameterized rustc types may require a new `ParameterizedOverTcx` impl here.

## Risks

Missing impls produce compile-time failures when trying to encode or decode new lazy metadata types.

Incorrectly classifying a type as trivially parameterized could mask a lifetime-bearing value that should be remapped to `'tcx`, creating type-safety or interner misuse problems. The explicit parameterized list is safer for types that actually carry `'tcx`.

The `parameterized_over_tcx!` macro intentionally accepts fake paths rather than arbitrary real paths because of parsing ambiguity. Contributors need to follow that pattern when adding new lifetime-parameterized types.

The lists must stay synchronized with metadata schema growth in `mod.rs`; otherwise adding fields to `CrateRoot` or `LazyTables` can fail far from the schema definition.

## Test/build signals

The primary signal is successful type checking of metadata encoder/decoder code after schema changes. Because this file is type-level, most mistakes surface as compile errors.

Runtime coverage comes indirectly from decoding tables containing lifetime-bound values: types, constants, predicates, MIR bodies, exported symbols, allocations, and trait refs.

Adding a new metadata field should be validated by a compiler build and by downstream crate tests that actually force lazy decoding of that field, not just metadata emission.
