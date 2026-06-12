# Research: sources/rust-clippy/clippy_lints/src/borrow_deref_ref.rs

## Purpose

`borrow_deref_ref.rs` implements `BORROW_DEREF_REF`, detecting `&*x` where `x` is already an immutable reference and the reborrow usually has no effect.

## Important APIs/Data Structures

The pass is `BorrowDerefRef`. Helper `potentially_bound_to_mutable_ref` detects `let` patterns with explicit `ref mut` bindings. The check uses parent-expression analysis, mutability queries, closure capture checks, temporary-value detection, and trait lookup for `Deref`.

## Control Flow

`check_expr` matches immutable address-of applied to a deref expression, then verifies the target type is an immutable reference, the expression is not from expansion or proc macro output, the parent context is not better handled by `DEREF_ADDROF`, mutability coercions are safe, and replacement will not alter closure-captured borrow lifetimes. It suggests removing `&*`, and may add a secondary `&**` suggestion when the inner type implements `Deref`.

## Dependencies

Dependencies include Clippy diagnostics, source helpers, reference lint constants, trait and mutability helpers, closure/upvar utilities, rustc HIR expression and node types, MIR mutability, and type APIs.

## Integration Points

This standalone late lint interacts with the `reference::DEREF_ADDROF` lint to avoid duplicate or contradictory diagnostics. It uses type information to distinguish harmless reborrows from meaningful mutability or lifetime cases.

## Risks

Risks include subtle lifetime shortening behavior, temporary creation, closure upvar capture, and mutable-ref pattern binding. The file contains several guards to avoid machine-applicable suggestions in those cases.

## Test/Build Signals

Build signals are successful use of parent HIR and typeck APIs. Tests should cover simple `&*ref`, nested derefs, mutable borrow contexts, `*&*` overlap, temporary values, closure captures, proc macros, and types with or without `Deref`.
