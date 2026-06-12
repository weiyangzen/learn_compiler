# Research: sources/rust/compiler/rustc_mir_transform/src/mentioned_items.rs

## Purpose
`mentioned_items.rs` implements the required `MentionedItems` MIR pass. It records generic item mentions that later monomorphization must consider, without directly creating monomorphized items during MIR transformation.

## Important APIs/Data Structures
The main pass type is `MentionedItems`, backed by `MentionedItemsVisitor<'a, 'tcx>`. The visitor stores `TyCtxt`, a `Body`, and `Vec<Spanned<MentionedItem<'tcx>>>`. It emits `MentionedItem::Fn`, `MentionedItem::Drop`, `MentionedItem::UnsizeCast`, and `MentionedItem::Closure`.

## Control Flow
`run_pass` creates the visitor, walks the whole body, then writes results with `body.set_mentioned_items`. `visit_terminator` records call/tail-call function types, drop operand types, and inline-asm symbolic functions. `visit_rvalue` records pointer coercions that can require vtables, closure-to-fn-pointer casts, and function reification casts.

## Dependencies
The pass depends on MIR visitors, `PointerCoercion`, `MentionedItem`, type queries through `TyCtxt`, and span preservation through `Spanned`.

## Integration Points
The comments say this visitor must stay in sync with `rustc_monomorphize::collector`. It is wired into runtime MIR and shim pass sequences where mentioned-item metadata must be available to later collection.

## Risks
Missing a new MIR construct or pointer coercion here can cause monomorphization to overlook required functions, drop glue, closures, or vtables. Over-collection is safer but may increase codegen work.

## Test/Build Signals
Relevant signals are successful MIR validation after this required pass, monomorphization/codegen tests involving indirect calls, drops, inline asm `sym`, unsizing, closure reification, and vtable generation.
