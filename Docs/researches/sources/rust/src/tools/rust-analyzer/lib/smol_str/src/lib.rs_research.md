# Research: sources/rust/src/tools/rust-analyzer/lib/smol_str/src/lib.rs

## Purpose
Implements `SmolStr`, an immutable small-string optimized type with O(1) clone, inline storage for up to 23 bytes, static whitespace substring optimization, and heap storage through `Arc<str>`.

## Important APIs/data structures
Public surface includes `SmolStr`, `SmolStrBuilder`, `ToSmolStr`, `StrExt`, and `format_smolstr!`. Internally, `Repr` is `Inline { len: InlineSize, buf }`, `Static(&'static str)`, or `Heap(Arc<str>)`. `InlineSize` is a niche-friendly `repr(u8)` enum from 0 to 23. Constants `INLINE_CAP`, `WS`, `N_NEWLINES`, and `N_SPACES` define stack and whitespace behavior.

## Control flow
Constructors try `Repr::new_on_stack`: inline first, then static substring of the prebuilt newline-space string, otherwise heap. Clone uses a cold path for heap `Arc` clones and raw bitwise copy for non-heap variants. Iterator builders accumulate inline bytes until capacity is exceeded, then transition to heap. `StrExt` methods use inline ASCII fast paths when possible and fall back to standard string allocation for large or expanding cases.

## Dependencies
Supports `no_std` with `alloc`. Uses `alloc::{String, Box, Arc, Cow}`, core formatting, hashing, ordering, iterators, and optional `arbitrary`, `borsh`, and `serde` modules.

## Integration points
Used wherever rust-analyzer needs compact token-like strings. `Cargo.toml` gates serialization modules. The debugger visualizer is linked by crate attribute. Tests and benches exercise representation boundaries and string transformation APIs.

## Risks
Several unsafe blocks rely on strict UTF-8 and inline-length invariants. `SmolStr::from(String)` currently copies into `Arc<str>` rather than reusing `String` allocation for heap cases. The static whitespace optimization assumes the precomputed `WS` slice remains correctly shaped. ASCII replacement fast paths require mapper functions to preserve UTF-8.

## Test/build signals
`tests/test.rs` covers size, traits, conversions, property roundtrips, builder transitions, Unicode cases, and feature-gated serde/borsh. The inline unit test checks size-hint recovery. Criterion benches watch performance-sensitive paths.
