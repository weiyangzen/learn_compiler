# Research: sources/rust/compiler/rustc_middle/src/middle/lang_items.rs

## Purpose
This file provides helper methods for querying required language items and mapping language-item traits to compiler closure kinds.

## Important APIs/Data Structures
`TyCtxt::require_lang_item` returns a `DefId` or emits a fatal `RequiresLangItem` diagnostic. `is_lang_item` and `as_lang_item` map between `DefId` and `LangItem`. `fn_trait_kind_from_def_id`, `async_fn_trait_kind_from_def_id`, `fn_trait_kind_to_def_id`, and `async_fn_trait_kind_to_def_id` translate between `Fn`-family lang items and `ty::ClosureKind`. `is_fn_trait` identifies ordinary `Fn` traits. Free function `required` decides whether a lang item must exist under the current panic strategy.

## Control Flow
The helper methods mainly match on `LangItem` results from `self.lang_items()`. `required` branches on `PanicStrategy`: `Abort` exempts EH personality and catch typeinfo, `Unwind` requires all items, and `ImmediateAbort` requires none.

## Dependencies
The module depends on `rustc_hir::LangItem`, `DefId`, `Span`, target panic strategy, `TyCtxt`, `ty::ClosureKind`, and the `RequiresLangItem` diagnostic type.

## Integration Points
Type checking, lowering, trait selection, closure handling, panic runtime handling, and codegen use these helpers to locate compiler-intrinsic items. Fatal missing-lang-item diagnostics centralize through `require_lang_item`.

## Risks
Incorrect panic-strategy exemptions can require unused lang items or miss necessary runtime symbols. Mapping async and non-async function traits to closure kinds must stay synchronized with HIR lang-item definitions. `require_lang_item` fatally aborts, so callers should only use it when the item is truly mandatory.

## Test/Build Signals
No-std, panic abort, panic unwind, immediate abort, closure trait, async closure trait, and missing-lang-item UI tests validate behavior. Building crates without EH support exercises the `required` filtering.
