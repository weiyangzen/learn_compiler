# Research: sources/rust/compiler/rustc_mir_transform/src/coverage/hir_info.rs

## Purpose

`hir_info.rs` extracts HIR-level context that MIR alone does not provide for coverage instrumentation. It records the function source hash, async status, usable signature span, body span, and source holes such as nested items, closures, and const blocks.

## Important APIs and Data Structures

- `ExtractedHirInfo` contains `function_source_hash`, `is_async_fn`, optional `fn_sig_span`, `body_span`, and `hole_spans`.
- `extract_hir_info(tcx, def_id)` is the main API.
- `hash_mir_source()` reads the owner hash including bodies and converts it to the coverage hash.
- `extract_hole_spans_from_hir()` uses a `HolesVisitor` to collect spans excluded from the enclosing function's coverage.

## Control Flow

The extractor redirects synthetic MIR bodies, such as async closures, to their HIR parent. It fetches the HIR node and body, detects async function signatures, adjusts closure body spans back to the declaration context when possible, and accepts a signature span only if it shares context and source file with the body and precedes it. It computes the source hash and then walks the HIR body, recording nested items, closures, and const blocks as holes without descending into their children.

## Dependencies

The file depends on HIR intravisit, `TyCtxt`, `LocalDefId`, `Span`, HIR node/body APIs, source-map file lookup, and HIR owner hashes. It uses `nested_filter::OnlyBodies` so visitor recursion includes nested non-item bodies where appropriate.

## Integration Points

`coverage/mod.rs` calls `extract_hir_info()` before building mappings. `spans.rs` uses `is_async_fn`, `fn_sig_span`, `body_span`, and `hole_spans` to refine MIR spans. `mappings.rs` uses the body span expansion context for branch mapping restrictions. The source hash is stored in `FunctionCoverageInfo` for coverage map identity.

## Risks

Signature span acceptance is intentionally strict; macro or context changes can cause the signature not to be mapped. Closure body unexpansion is a targeted correction and may not cover all macro/desugaring cases. Hole collection must avoid accidentally covering nested functions or closures as part of the parent while still traversing anonymous constants. Synthetic-MIR parent recursion assumes the parent has the expected HIR body.

## Test and Build Signals

Coverage tests for async functions, closures, const blocks, nested items, and macro-expanded closures should show correct body/signature spans and no parent coverage for nested bodies. Hash availability is required when coverage is enabled; missing hashes should fail early through the `expect`. Span-context tests are important because later refinement drops mismatched spans.
