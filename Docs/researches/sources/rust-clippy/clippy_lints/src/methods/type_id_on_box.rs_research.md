# Research: sources/rust-clippy/clippy_lints/src/methods/type_id_on_box.rs

## Purpose
Warns when `.type_id()` is called on `Box<dyn Trait>`, which returns the `TypeId` of the box type rather than the boxed value.

## Important APIs/Data Structures
The entry point is `pub(super) fn check`. Helper `is_subtrait_of_any` determines whether the dynamic trait object is `Any` or has `Any` as a supertrait, enabling a dereference suggestion.

## Control Flow
The check inspects receiver adjustments to find a reference to `Box<dyn ...>`. It emits a diagnostic explaining the boxed-type result, suggests `TypeId::of::<Box<_>>()` for intentional cases, and suggests dereferencing first when the trait object can support value `type_id`.

## Dependencies
Uses adjustment lists, dynamic trait predicates, super-predicate inspection, trimmed type printing, snippets, and diagnostic notes.

## Integration Points
Emits `TYPE_ID_ON_BOX`; the method dispatcher supplies the receiver and call span for `type_id`.

## Risks
The dereference suggestion is only useful for `Any`-compatible trait objects. Other trait objects still get the warning but no dereference fix.

## Test/Build Signals
Tests should cover `Box<dyn Any>`, subtraits of `Any`, unrelated trait objects, nested references, and intentional `TypeId::of` alternatives.
