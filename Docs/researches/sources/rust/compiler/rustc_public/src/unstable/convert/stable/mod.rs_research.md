# Research: sources/rust/compiler/rustc_public/src/unstable/convert/stable/mod.rs

## Purpose

`stable/mod.rs` is the root for rustc internal to stable conversions and provides small shared conversions for HIR/rustc metadata not specific to ABI, MIR, or type modules.

## Important APIs and Data Structures

- Submodules: `abi`, `mir`, and `ty`.
- `Stable` impls cover `rustc_hir::Safety`, `rustc_hir::Constness`, `rustc_middle::ty::Asyncness`, `FieldIdx`, `CoroutineSource`, `CoroutineKind`, `rustc_span::Symbol`, `rustc_span::def_id::DefId`, and `rustc_span::Span`.
- Stable outputs include `crate::mir::Safety`, `crate::ty::Constness`, `crate::ty::Asyncness`, coroutine kind/source enums, `Symbol`, `DefId`, and `Span`.

## Control Flow

Simple enums are converted by direct variant matching. Coroutine kind conversion distinguishes async, gen, async-gen, and coroutine movability. Symbols stringify. `DefId` and `Span` conversions allocate stable handles through `Tables`.

## Dependencies

The module depends on `rustc_abi::FieldIdx`, `rustc_hir`, `rustc_middle::ty`, `rustc_span`, bridge `Tables`, `CompilerCtxt`, and `BridgeTys`.

## Integration Points

The MIR and type conversion modules reuse these shared conversions for safety, constness, asyncness, coroutine metadata, symbols, spans, and definition IDs.

## Risks

These direct mappings must be updated when rustc adds enum variants. `DefId` and `Span` conversion depends on shared table state for stable identity.

## Test and Build Signals

Build catches enum exhaustiveness. Runtime signals include conversion of safe/unsafe functions, const/non-const functions, async and non-async functions, coroutine variants, symbols, spans, and repeated `DefId` conversions preserving table identity.
