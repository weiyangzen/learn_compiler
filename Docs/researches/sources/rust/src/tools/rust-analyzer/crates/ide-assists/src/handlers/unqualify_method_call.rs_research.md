# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/unqualify_method_call.rs

## Purpose
This handler rewrites universal function call syntax into method-call syntax. It converts calls like `core::ops::Add::add(2, 2)` or `<u32 as Add>::add(2, 2)` into `2.add(2)`, inserting a trait import when needed.

## Important APIs/Data Structures
The entry point is `unqualify_method_call(acc, ctx)`. The helper `add_import` handles trait imports. It uses `ast::CallExpr`, `ast::PathExpr`, `ast::Path`, `HasArgList`, `ExprPrecedence`, `hir::PathResolution`, `ModuleDef::Function`, and `AsAssocItem`.

## Control Flow
The assist finds a call expression whose callee is a path expression and requires the cursor selection to be within that path. It extracts the first argument as the future receiver, the remaining args as the new method args, and resolves the path to a function. The function must have a self parameter. The edit builds a method call with the first argument parenthesized if postfix precedence requires it, replaces the original call, and imports the trait when the function is an associated item from a trait whose methods are not currently usable in scope.

## Dependencies
The handler depends on HIR path resolution and trait method visibility checks. Import insertion uses `ide_db::imports::insert_use::{ImportScope, insert_use_with_editor}` through the helper. Syntax construction is used for argument lists and method calls.

## Integration Points
The assist registers as `unqualify_method_call`. It integrates with trait import configuration through `ctx.config.insert_use` and supports both normal qualified trait paths and angle-bracket qualified trait syntax.

## Risks
The first argument becomes the receiver, so preserving precedence is necessary for expressions like references or binary operations. Import insertion must avoid importing placeholder or unqualified paths such as `<_>`. The assist rejects functions without self parameters but otherwise relies on semantic resolution to distinguish valid UFCS calls.

## Test/Build Signals
Tests cover inherent methods, trait methods with imports, angle-bracket qualified paths, already imported traits, single-argument methods, receiver parenthesization, cursor-position rejection, no-self functions, and usage inside impl contexts.
