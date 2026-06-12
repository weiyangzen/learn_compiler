# Research: sources/rust/compiler/rustc_attr_parsing/src/attributes/mod.rs

## Purpose
Defines the attribute parser framework used by all concrete parsers in this crate: parser traits, duplicate policy, safety classification, and adapters for simple single or combining attributes.

## Important APIs/data structures
Core APIs are `AttributeParser`, `SingleAttributeParser`, `NoArgsAttributeParser`, and `CombineAttributeParser`. Adapter structs `Single<T>`, `WithoutArgs<T>`, and `Combine<T>` implement state management. `OnDuplicate` controls duplicate diagnostics, and `AttributeSafety` marks attributes that require `#[unsafe(...)]`.

## Control flow
An `AttributeParser` declares accepted paths and callbacks. The context invokes callbacks while scanning syntactic attributes, then calls `finalize` to emit optional `AttributeKind`. `Single` stores the first converted attribute and applies duplicate policy. `WithoutArgs` validates no-arg shape before creating a marker. `Combine` accumulates many parsed items and converts them into one semantic attribute.

## Dependencies
Uses `rustc_feature::AttributeTemplate`, `rustc_hir::attrs::AttributeKind`, spans/symbols, `ThinVec`, `AcceptContext`, `FinalizeContext`, `ArgParser`, and target checking.

## Integration points
Concrete modules implement these traits and are registered in `crate::context::ATTRIBUTE_PARSERS`. The prelude module re-exports common items for parser implementations.

## Risks
All concrete parser behavior relies on correct adapter semantics. `AttributeParser::finalize` is unconditional, so parser state must accurately distinguish absent attributes from present-but-invalid attributes.

## Test/build signals
Unit or UI coverage should include duplicate policies, no-arg validation, combine accumulation over multiple attributes, unsafe-attribute metadata, and parser finalization that returns `None` when no attribute was seen.
