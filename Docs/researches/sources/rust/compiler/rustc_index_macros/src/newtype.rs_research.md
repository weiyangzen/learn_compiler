# Research: sources/rust/compiler/rustc_index_macros/src/newtype.rs

## Purpose

This file implements parsing and code generation for `newtype_index!`, producing compact `u32`-backed typed index structs with compiler-friendly conversions and optional trait implementations.

## Important APIs/Data Structures

`Newtype(TokenStream)` implements `syn::parse::Parse` and stores the final generated output. The public helper `newtype(input)` parses macro input as `Newtype`. Generated items include the struct, constants, `from_usize`, `from_u32`, `from_u16`, unsafe `from_u32_unchecked`, `index`, `as_u32`, `as_usize`, arithmetic, `Idx`, conversions, equality, hashing, debug, optional `Step`, encoding, and stable hashing.

## Control Flow

Parsing collects outer attributes, visibility, struct name, and braced constants. Recognized attributes are consumed and converted into generation flags. The macro chooses a default maximum of `0xFFFF_FF00`, emits pattern-type layout under nightly gating, and injects optional impl blocks based on requested attributes.

## Dependencies

The file depends on `proc_macro2`, `quote`, and `syn`. Generated code references `rustc_index::Idx`, optional `rustc_serialize`, optional `rustc_data_structures::stable_hash`, and unstable standard traits under nightly gates.

## Integration Points

Generated index types are intended for `IndexVec`, `IndexSlice`, bit sets, interval sets, and compiler data structures that need domain-specific indices.

## Risks

The unsafe unchecked constructor relies on callers satisfying the max invariant. Pattern-type and niche layout assumptions are compiler-internal. Panics during macro parsing produce hard expansion failures.

## Test/Build Signals

Signals include successful macro expansion, size tests in `vec/tests.rs`, orderable range tests, and downstream compiler crates using generated constants or optional traits.
