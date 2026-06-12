# Research: sources/rust/compiler/rustc_middle/src/ty/codec.rs

## Purpose

`ty/codec.rs` provides shared encoding and decoding infrastructure for type-system data used by crate metadata and incremental compilation caches. It supports shorthand references into the encoded stream to avoid repeatedly encoding common types and predicates.

## Important APIs/Data Structures

`SHORTHAND_OFFSET` reserves shorthand discriminant space. `TyEncoder<'tcx>` extends `SpanEncoder` with position, shorthand maps, allocation encoding, and cross-crate clearing policy. `TyDecoder<'tcx>` extends `SpanDecoder` with interner access, shorthand caching, position switching, shorthand detection, and allocation decoding. `EncodableWithShorthand` abstracts values whose enum variant can be encoded with a shorthand. `RefDecodable` decodes arena-allocated references and slices.

## Control Flow

`encode_with_shorthand` checks whether a value was already encoded; if so, it emits the shorthand. Otherwise it encodes the value variant, computes the encoded length and enum discriminant, and records a shorthand only when the shorthand is an obvious size win. Decoding `Ty` and `Predicate` checks for shorthand bytes, reads the target position, seeks back via `with_position`, and interns or caches the decoded value. Other encode/decode impls preserve interning by rebuilding values through `TyCtxt` constructors and arena allocation helpers.

## Dependencies

The file depends on serialization traits, span codecs, type interning APIs, arenas, MIR places/bodies, allocations/provenance, canonical variable kinds, mono items, associated trait impl sources, and arena type lists from HIR and rustc_middle.

## Integration Points

Metadata encoding, incremental cache encoding, and cross-crate decoding use these traits and impls for `Ty`, predicates, clauses, regions, constants, patterns, valtrees, ADT defs, generic args, MIR places, allocations, and many arena-backed lists. The exported `implement_ty_decoder!` macro wires a concrete decoder to primitive `Decoder` methods.

## Risks

Shorthand encoding depends on discriminant size assumptions and stream positions; incorrect offsets or cache reuse could corrupt metadata. Decoding must always re-intern through the active `TyCtxt`. Packed or arena-backed data must avoid invalid references and preserve lifetimes. Adding new arena types may require appropriate `RefDecodable` support.

## Test/Build Signals

Build signals include successful metadata and incremental compilation crate builds. Test signals should include incremental rebuilds, cross-crate metadata round trips, repeated type/predicate shorthand reuse, allocation/provenance decoding, MIR body decoding, generic args and bound variable lists, and regression tests for decoder position restoration.
