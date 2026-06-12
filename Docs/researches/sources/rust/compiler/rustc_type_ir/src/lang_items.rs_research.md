# Research: sources/rust/compiler/rustc_type_ir/src/lang_items.rs

## Purpose

`lang_items.rs` defines solver-facing language item enums that can be mapped onto each compiler implementation's internal lang-item representation. The new trait solver uses these symbolic names to request traits, ADTs, and associated projections without depending on rustc_middle enums.

## Important APIs/Data Structures

- `SolverProjectionLangItem` names associated items such as `FutureOutput`, `Metadata`, coroutine yield/return, async function outputs, and field metadata projections.
- `SolverAdtLangItem` names ADTs such as `Option`, `Poll`, and `DynMetadata`.
- `SolverTraitLangItem` names traits such as `Sized`, `Clone`, `Copy`, `Fn*`, `Future`, `Iterator`, coroutine traits, unsizing traits, and field/transmute-related traits.

## Control Flow

The file contains only enum declarations. Control flow occurs in interner methods such as `require_*_lang_item`, `is_*_lang_item`, and `as_*_lang_item`, which translate these enums into concrete IDs.

## Dependencies

There are no local type-IR dependencies beyond standard derives. The enums are consumed by `interner.rs`.

## Integration Points

These enums are part of the `Interner` trait's language-item API. Solver code can request a well-known trait or projection by enum value and let the concrete interner decide how to resolve, require, or compare it.

## Risks

Adding or renaming entries requires every interner implementation to update its mapping. A wrong mapping can make solver behavior unsound or produce confusing diagnostics because a built-in rule may apply to the wrong trait, ADT, or associated item.

## Test/Build Signals

Build failures in interner mappings are the first signal. Behavioral signals include solver tests for `Sized`, `Copy`, function traits, `Future::Output`, coroutine traits, dyn metadata, unsizing, field projection, and lang-item-missing diagnostics.
