# Research: sources/rust/compiler/rustc_mir_transform/src/elaborate_drop.rs

## Purpose

`elaborate_drop.rs` provides the generic machinery for expanding MIR drop terminators into explicit drop-flag checks, destructor calls, field drop ladders, array/slice drop loops, box-content drops, and optional async-drop paths. It is parameterized by a `DropElaborator` implementation that supplies move-path and drop-flag knowledge.

## Important APIs and Data Structures

- `DropStyle` classifies drops as `Dead`, `Static`, `Conditional`, or `Open`.
- `DropFlagMode` distinguishes shallow and deep flag operations.
- `Unwind` represents cleanup targets or in-cleanup termination behavior.
- `DropElaborator` trait supplies MIR access, typing context, drop style, drop flags, and subpath relationships.
- `elaborate_drop()` is the public entry point.
- `DropCtxt` owns the recursive drop elaboration state and block-building helpers.

## Control Flow

`elaborate_drop()` builds a `DropCtxt` and dispatches based on deep drop style. Dead drops become gotos, static drops become direct drop terminators or async-drop sequences, conditional drops branch on drop flags, and open drops expand into subfield/subelement drops. ADTs use drop ladders over fields and variants, with separate normal and unwind half-ladders and optional dropline ladders for coroutine async drop. Arrays and slices use drop loops with current index and length temps. Box open drops extract the pointer and drop the interior before the destructor. Destructor calls are emitted synchronously or through async-drop construction when the feature/body context allows it. Helper blocks reset drop flags, test flags, switch on discriminants, and create cleanup-aware MIR blocks through `MirPatch`.

## Dependencies

The file depends on MIR construction APIs, `MirPatch`, ABI field/variant indices, HIR lang items, type normalization/layout/drop queries, trait selection for async drop, pointer coercions, constants, spans, and tracing. It also uses itertools for ladder construction and many `TyKind` cases.

## Integration Points

Concrete drop elaboration passes implement `DropElaborator` to connect this generic machinery to move-path data and drop flags. The generated MIR feeds later state transformation for async drops, codegen drop glue, and cleanup handling. Box-specific code aligns with `elaborate_box_derefs.rs` representation assumptions. Coroutine dropline support integrates with async drop/yield expansion later in the pipeline.

## Risks

This code is highly semantic: wrong drop-flag ordering can cause double drops or leaks, and wrong unwind ladders can violate cleanup semantics or MSVC funclet constraints. Async drop generation depends on feature gates, coroutine context, lang items, trait selection, and staged-API restrictions. Large arrays can cause memory pressure, so the code uses ranges/subslices for partially moved array patterns. Switching on an ADT discriminant after freeing it is avoided through flag-test placement. Box and destructor handling must preserve Rust's precise drop order.

## Test and Build Signals

Tests should cover conditional drops, partial moves, structs/enums/unions, boxes, arrays and slices, panicking destructors, cleanup paths, coroutines, async drop feature behavior, missing/invalid async drop impls, and large arrays. MIR validation should check CFG correctness, cleanup flags, drop flag reads/writes, and absence of direct box derefs in generated drop code. Runtime tests should catch double drops, leaks, wrong drop order, and panic/unwind behavior.
