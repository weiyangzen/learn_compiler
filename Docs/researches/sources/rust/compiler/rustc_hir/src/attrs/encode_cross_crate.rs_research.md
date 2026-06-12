# Research: sources/rust/compiler/rustc_hir/src/attrs/encode_cross_crate.rs

## Purpose

This file defines which parsed attributes are serialized into crate metadata and therefore observable from downstream crates through attribute queries. It separates attributes needed for cross-crate semantic analysis, rustdoc, diagnostics, or layout from attributes that are local-only implementation details.

## Important APIs/Data Structures

`EncodeCrossCrate` is a two-variant enum, `Yes` or `No`. The main API is `AttributeKind::encode_cross_crate`, an exhaustive match over all `AttributeKind` variants. The return value is a compact policy gate used by metadata encoding.

## Control Flow

The control flow is a single exhaustive `match` on `self`. Variants needed by downstream crates return `Yes`; local codegen, crate-level configuration, parser-only, test-only, and internal debug variants generally return `No`. Comments identify some rustdoc-specific reasons, such as preserving `LinkName`, `LinkSection`, `NoMangle`, and `NonExhaustive`.

## Dependencies

It depends only on `crate::attrs::AttributeKind` and the local `EncodeCrossCrate` enum. Its practical dependencies are implicit: the match must stay synchronized with every variant in `data_structures.rs`.

## Integration Points

This policy is used during metadata encoding. Downstream queries such as `tcx.get_all_attrs(did)` can only observe attributes that return `Yes`. It directly integrates with rustdoc, stability checking, diagnostic items, language items, layout-affecting SIMD lane limits, and other cross-crate semantic queries.

## Risks

The largest risk is policy drift when adding a new `AttributeKind` variant. Returning `No` for an attribute needed downstream can cause missing diagnostics, incorrect rustdoc output, or cross-crate semantic bugs. Returning `Yes` unnecessarily increases metadata size and can expose implementation details. Exhaustiveness protects builds from missing variants, but it does not validate that the chosen policy is correct.

## Test/Build Signals

Build failures catch newly added `AttributeKind` variants not handled here. Cross-crate compile tests, rustdoc tests, metadata-size/performance checks, and UI tests involving downstream diagnostics are the strongest behavioral signals. Tests should include both local and external-crate uses for any changed policy.
