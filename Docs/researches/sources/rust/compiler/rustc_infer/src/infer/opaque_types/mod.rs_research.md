# Research: sources/rust/compiler/rustc_infer/src/infer/opaque_types/mod.rs

## Purpose

This file handles old-solver inference for opaque types. It replaces definable opaques with inference variables when needed, registers provisional hidden types, equates duplicate hidden types, and emits obligations requiring hidden types to satisfy opaque item bounds.

## Important APIs/data structures

- `replace_opaque_types_with_inference_vars` folds a value, replacing definable opaque aliases with fresh type variables and collecting obligations.
- `handle_opaque_type` detects an opaque on either side of a relation and delegates to hidden-type registration.
- `register_hidden_type` inserts the hidden type and adds item-bound goals.
- `register_hidden_type_in_storage` exposes storage-only insertion.
- `insert_hidden_type` is typing-mode-sensitive and equates new hidden types with previous or HIR typeck-hidden types.
- `add_item_bounds_for_hidden_type` creates well-formedness and explicit bound goals for the concrete hidden type.

## Control flow

The replacement path exits early for the next trait solver or values without opaques. Otherwise it folds types bottom-up and, for a definable non-escaping opaque, creates a type variable and calls `handle_opaque_type`. `handle_opaque_type` attempts both orientations of a pair, rejects non-definable local opaques, emits a diagnostic for some TAIT-as-hidden-type cases, and registers the hidden type.

Registration first calls `insert_hidden_type`, then adds item bounds. In coherence mode insertion records ambiguity instead of defining the opaque. In analysis mode it stores the hidden type and equates it with any previous hidden type. In borrowck mode it equates either with a previous entry or the HIR typeck-inferred hidden type, replacing erased regions with fresh region variables. Bound generation always adds a `WellFormed(hidden_ty)` goal, rewrites same opaque mentions to the hidden type, and creates projection goals for associated type aliases that cannot be normalized here.

## Dependencies

The module depends on `InferCtxt`, `InferOk`, `DefineOpaqueTypes`, `RegionVariableOrigin`, `OpaqueTypeKey`, `ProvisionalHiddenType`, `TypingMode`, trait `Goal`/`Obligation` types, `BottomUpFolder`, spans, HIR `OpaqueTyOrigin`, and the local `table` module.

## Integration points

This code is used when type inference relates `impl Trait`/TAIT aliases to concrete hidden types. It integrates with the opaque storage in `InferCtxtInner`, the general relation API via `self.at(...).eq`, and downstream fulfillment through generated goals. It is explicitly old-solver code; several paths assert or early-return when `next_trait_solver` is active.

## Risks

Typing-mode behavior is delicate: analysis, borrowck, and coherence intentionally differ. Missing item-bound goals can accept hidden types that do not satisfy the opaque contract. Duplicate hidden types must be equated, not silently overwritten. The borrowck path relies on HIR typeck hidden types and fresh region replacement for erased regions. Projection replacement is a local workaround for lack of normalization in this crate and is flagged by FIXME comments for RPITIT and inherent associated types.

## Test/build signals

Signals come from opaque type and `impl Trait` tests, especially duplicate hidden type definitions, TAIT diagnostics, borrowck rechecking of hidden types, conditionally const opaques, and associated type bounds in opaque item bounds. There are no unit tests in this file.
