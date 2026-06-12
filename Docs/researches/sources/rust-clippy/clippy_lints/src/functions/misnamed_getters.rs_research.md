# Research: sources/rust-clippy/clippy_lints/src/functions/misnamed_getters.rs

## Purpose

`misnamed_getters.rs` detects simple getter methods whose method name corresponds to one field but whose body returns another field of the same type.

## Important APIs/Data Structures

The public helper is `check_fn`. It uses HIR `FnKind`, `FnDecl`, `Body`, `ImplicitSelfKind`, field expressions, block/unsafe-block recognition, and rustc ADT field type information.

## Control Flow

The check only handles methods taking exactly `self` by value or reference. It normalizes method names by stripping `_mut` for `&mut self` and `_unchecked` for unsafe methods. It then accepts a body that is just a final field expression, possibly borrowed or wrapped in a user unsafe block, finds the used field and a field matching the getter name through the receiver's adjusted types, and suggests replacing the field name if both fields have equal types.

## Dependencies

Dependencies include Clippy diagnostics, snippets, rustc HIR expression and method metadata, type adjustments, and ADT field metadata.

## Integration Points

The module is called from the `Functions` late pass for every function-like item and only proceeds for methods. It complements broader function-style lints by using type-aware body inspection.

## Risks

False negatives are intentional for complex getter bodies, tuple fields, methods with arguments, and correct fields reachable only through deeper autoderef paths. Suggestions are `MaybeIncorrect` because names and field reachability can be semantically intentional.

## Test/Build Signals

Tests should cover immutable and mutable getters, `_mut` and `_unchecked` suffix handling, borrowed returns, unsafe block bodies, sub-getters through autoderef, same-type and different-type fields, tuple fields, and non-getter methods.
