# Research: sources/rust/src/tools/clippy/clippy_lints/src/dereference.rs

## Purpose
This module implements four reference/dereference lints: `EXPLICIT_AUTO_DEREF`, `EXPLICIT_DEREF_METHODS`, `NEEDLESS_BORROW`, and `REF_BINDING_TO_REFERENCE`. Together they detect redundant `*`, `&`, explicit `deref()` calls, and `ref` bindings that create references to references.

## Important APIs/Data Structures
`Dereferencing<'tcx>` is a stateful `LateLintPass`. Key state includes `state: Option<(State, StateData)>` for reference-operation chains, `skip_expr` for UFCS deref path expressions, `ref_locals` for delayed pattern-binding diagnostics, and `outermost_deref_impl` to suppress deref-method linting inside `Deref` implementations. `State`, `RefOp`, `DerefedBorrow`, `RefPat`, and `TyCoercionStability` encode the chain analysis and suggestion safety.

## Control Flow
`check_expr` parses each expression as a reference operation with `try_parse_ref_op`, updates or flushes the chain state, computes use-site adjustments through `get_expr_use_site`, and emits diagnostics through `report` when a chain ends. `check_pat`, `check_local_usage`, and `check_body_post` track `ref` bindings and their uses before deciding whether to replace the binding or insert address-of operations at use sites. `check_item` and `check_item_post` maintain whether traversal is inside a `Deref` or `DerefMut` impl.

## Dependencies
The module depends heavily on rustc HIR, typeck adjustments, type stability checks, expression precedence, snippet generation, `clippy_utils` use-site analysis, trait detection, manual-drop adjustment helpers, and diagnostic utilities.

## Integration Points
It is a central late pass for reference simplification and interacts with rustc auto-deref/auto-borrow behavior. It also defers to uplifted rustc lints for some reference/copy cases and respects lint allow levels.

## Risks
This is high-risk suggestion code because removing references can change trait resolution, method lookup, moves, reborrows, raw-pointer autorefs, array-to-slice coercions, or `ManuallyDrop` field behavior. The state machine has many guardrails for macros, inference, method chains, block expressions, trait methods on references, and explicit type annotations.

## Test/Build Signals
Tests should stress nested borrow/deref chains, UFCS and method-call deref forms, method chains excluded from linting, field access through deref, mutable reborrows, explicit type annotations with inference, raw pointers, arrays to slices, `ManuallyDrop`, macro/proc-macro spans, or-pattern ref bindings, and code inside `impl Deref`.
