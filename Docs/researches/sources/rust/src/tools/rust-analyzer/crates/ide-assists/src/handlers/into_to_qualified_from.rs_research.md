# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/into_to_qualified_from.rs

## Purpose
This handler implements `into_to_qualified_from`, converting an `.into()` method call into a fully qualified `From::from`-style constructor call for the inferred destination type. For example, `a.into()` can become `B::from(a)` when the target type is `B`.

## Important APIs/Data Structures
- `into_to_qualified_from(acc, ctx)` is the entry point.
- `ast::MethodCallExpr` provides the method name and receiver.
- `sema.resolve_method_call` identifies the called function.
- `AsAssocItem::implemented_trait` and `FamousDefs::core_convert_Into` verify that the method belongs to `Into`.
- `type_of_expr(...).adjusted()` obtains the destination type after adjustments.
- `HirDisplay::display_source_code` renders the destination type in the current module.

## Control Flow
The assist finds a method call at the cursor, extracts the name reference and receiver, resolves the method, and gets the lexical scope. It checks whether the resolved method's implemented trait is exactly `core::convert::Into`. If so, it computes the adjusted type of the method call expression and rejects unknown types.

The adjusted type is rendered as source code from the current module. The replacement is either `Type::from(receiver)` for simple alphanumeric/colon-only type strings, or `<Type>::from(receiver)` for complex rendered types that require qualification brackets.

## Dependencies
This file depends on HIR semantic method resolution, famous definition lookup, adjusted type inference, source-code display for types, and AST method-call syntax access.

## Integration Points
The assist is registered as `AssistId::generate("into_to_qualified_from")`. It is a local single-edit assist and uses the name reference range as the assist target while replacing the whole method call expression.

## Risks
Applicability depends on successful target type inference; unknown adjusted types are rejected. The simple-vs-complex type formatting check only permits alphanumeric characters and `:`, so generic, reference, tuple, or other complex types go through `<...>::from`. The code returns `Some(())` even when the resolved method is not `Into`, relying on not adding an assist rather than signaling a hard failure.

## Test/Build Signals
Tests in the file exercise direct `Into` conversions, generic and complex destination types, rejection for non-`Into` methods, and unknown type situations through minicore `from` fixtures.
