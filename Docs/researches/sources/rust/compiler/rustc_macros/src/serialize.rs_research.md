# Research: sources/rust/compiler/rustc_macros/src/serialize.rs

## Purpose

This file generates rustc serialization derives for multiple encoder/decoder contexts: ordinary span-aware encoding, no-context encoding, type-context encoding, metadata encoding, blob decoding, and lazy decoding.

## Important APIs/data structures

Public helper functions include `type_decodable_derive`, `blob_decodable_derive`, `lazy_decodable_derive`, `decodable_derive`, `decodable_nocontext_derive`, `type_encodable_derive`, `meta_encodable_derive`, `encodable_derive`, and `encodable_nocontext_derive`.

`decodable_body` and `encodable_body` are the common generators. They add implementation generics such as `__D: TyDecoder<'tcx>`, `__D: SpanDecoder`, `__E: TyEncoder<'tcx>`, or `EncodeContext<'__a, 'tcx>`.

## Control flow

Each entry point configures generics and trait bounds, then delegates to the shared body generator. Decode generation panics on unions, panics for zero-variant types, directly constructs single-variant values, or reads a variant tag before matching multi-variant enums. Encode generation binds by reference except reference-typed fields, emits a discriminant for multi-variant enums, then encodes fields in declaration order.

## Dependencies

The macro depends on `synstructure`, `syn`, `quote`, and `proc_macro2`. Generated code depends on `rustc_serialize::{Encodable, Decodable, Encoder, Decoder}`, `rustc_span::{SpanEncoder, SpanDecoder}`, `rustc_middle::ty::codec::{TyEncoder, TyDecoder, RefDecodable}`, and metadata `EncodeContext`/`LazyDecoder` names in expansion scope.

## Integration points

The derives are used by rustc metadata and incremental serialization types. Field order and enum tag numbering are ABI-like contracts for metadata compatibility because decode must mirror encode exactly.

## Risks

Variant index encoding changes would break serialized format compatibility. The u8 tag optimization switches to `usize` only at `u8::MAX` variants, so decoder and encoder thresholds must stay identical. Reference fields use `RefDecodable` only during decoding; missing implementations surface as downstream compile errors.

## Test/build signals

Builds of rustc crates deriving these traits are the main check. Metadata round-trip tests, incremental compilation tests, and bootstrap stage builds provide higher confidence that generated encoding remains compatible.
