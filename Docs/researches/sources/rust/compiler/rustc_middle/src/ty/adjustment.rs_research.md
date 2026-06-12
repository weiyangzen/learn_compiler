# Research: sources/rust/compiler/rustc_middle/src/ty/adjustment.rs

## Purpose

`ty/adjustment.rs` records implicit type-checker adjustments applied to expressions and patterns. These adjustments guide THIR/MIR lowering for autoderef, autoref, coercions, generic reborrows, and pattern deref ergonomics.

## Important APIs/Data Structures

`PointerCoercion` enumerates function pointer reification, unsafe fn pointer coercion, closure-to-fn-pointer, mut-to-const raw pointer, array-to-pointer, and unsizing coercions. `Adjustment<'tcx>` pairs an `Adjust` step with the target type. `Adjust` covers never-to-any, deref, borrow, pointer coercion, and generic reborrow. Other key types are `DerefAdjustKind`, `OverloadedDeref`, `AllowTwoPhase`, `AutoBorrowMutability`, `AutoBorrow`, `CoerceUnsizedInfo`, `CustomCoerceUnsized`, `PatAdjustment`, and `PatAdjust`.

## Control Flow

The module is mostly declarative. `Adjustment::is_region_borrow` detects region-borrow adjustments. `OverloadedDeref::method_call` finds the `Deref` or `DerefMut` lang item and returns its method `DefId`. `AutoBorrowMutability::new` folds mutability plus two-phase-borrow allowance into the stored form, and conversion back to HIR mutability discards the two-phase flag.

## Dependencies

It depends on HIR mutability/safety/lang items, spans, ABI field indices, type context, and `Ty`. THIR references `PointerCoercion` and `Adjust::GenericReborrow` semantics.

## Integration Points

Type checking records expression adjustments that later THIR and MIR lowering interpret. Coercion and method-call code use overloaded deref metadata. `CoerceUnsizedInfo` is returned by `coerce_impl_info`. Pattern type checking records `PatAdjustment` for match ergonomics and deref patterns.

## Risks

Adjustment order is semantically significant: autoderef, autoref, and unsize phases must be preserved. Two-phase borrow flags are intentionally narrow; recording them too broadly can accept borrow patterns MIR/dataflow cannot support. Deep struct unsizing details are not stored, so later phases must recompute from source and target types.

## Test/Build Signals

Build signals include successful THIR/MIR lowering of every `Adjust` and `PatAdjust`. Test signals should include method autoderef, overloaded deref, two-phase borrows, closure/fn pointer coercions, raw pointer coercions, unsizing arrays/slices/trait objects/struct tails, `CoerceUnsized` impl errors, generic reborrow lowering, and pattern deref ergonomics.
