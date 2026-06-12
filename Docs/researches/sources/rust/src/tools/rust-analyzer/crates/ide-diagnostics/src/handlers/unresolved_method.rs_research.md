# Research: sources/rust/src/tools/rust-analyzer/crates/ide-diagnostics/src/handlers/unresolved_method.rs

## Purpose
This handler reports method calls that do not resolve on the receiver type and offers fixes when a same-name callable field or associated function exists.

## Important APIs/data structures
It consumes `hir::UnresolvedMethodCall<'_>`, uses `HirDisplay`, `FileRange`, `InFile`, `TextRange`, `SmolStr`, syntax `MethodCallExpr` and `make` helpers, `AssistId`, `Label`, `SourceChange`, and `TextEdit`.

## Control flow
The entry point emits `E0599`, adding a suffix for same-name fields or associated functions. `fixes` creates a field-call fix only if the same-name field implements `FnOnce`, wrapping `receiver.field` in parentheses before the call. It also creates an associated-function fix by rewriting `receiver.method(args)` to `Type::method(receiver, args)` or `Type::<generics>::method(args)` depending on whether the receiver is needed as the first argument.

## Dependencies
The handler depends on semantic type lookup, callable field trait checks, associated-function parameter metadata, ADT/generic display, and original-range mapping.

## Integration points
It complements `unresolved_field.rs` by suggesting field calls when a method is absent but a callable field exists. It uses standard IDE assists for rewrite fixes.

## Risks
The associated-function rewrite has a FIXME for generic receiver parameter comparison and may be conservative or imperfect for complex generic ADTs. The field fix only applies to callable field types. Macro and cross-file range mismatches suppress fixes.

## Test/build signals
Tests cover associated-function diagnostics and rewrites, generics, receiver-as-first-argument cases, callable field fixes, non-callable fields, and nested generic display.
