# Research: sources/rust/compiler/rustc_ty_utils/src/common_traits.rs

## Purpose
This file provides fast query wrappers for checking whether a type implements common language-item traits such as `Copy`, `Sized`, `Freeze`, `Unpin`, and related marker traits.

## Important APIs/Data Structures
Providers include `is_copy_raw`, `is_use_cloned_raw`, `is_sized_raw`, `is_freeze_raw`, `is_unsafe_unpin_raw`, `is_unpin_raw`, and `is_async_drop_raw`. All delegate to `is_trait_raw`.

## Control Flow
Each provider passes a `LangItem` to `is_trait_raw`. That helper builds an inference context from the pseudo-canonical typing environment, resolves the lang item def id, and calls `type_known_to_meet_bound_modulo_regions`.

## Dependencies
The file depends on `TyCtxtInferExt`, `rustc_hir::lang_items::LangItem`, `DUMMY_SP`, and trait-selection's modulo-regions bound check.

## Integration Points
`provide` installs common trait providers into `rustc_middle::query::Providers`. Many compiler paths use these cheap queries for layout, move checking, drop behavior, and optimization decisions.

## Risks
Modulo-regions reasoning is intentionally approximate with respect to lifetimes. If a lang item is missing or mapped incorrectly, these queries can panic through `require_lang_item` or return incorrect marker-trait facts.

## Test/Build Signals
Signals include tests for `Copy`, `Sized`, `Freeze`, `Unpin`, async drop behavior, and compiler builds that require all queried lang items.
