# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/convert_nested_function_to_closure.rs

## Purpose
Implements `convert_nested_function_to_closure`, which rewrites a local function item inside another function-like body into a `let name = |params| body;` closure binding.

## Important APIs/Data Structures
The entry point locates an `ast::Name`, casts its parent to `ast::Fn`, and uses helper predicates `is_nested_function`, `is_generic`, `has_modifiers`, and `has_semicolon`. It relies on `ast::Fn` accessors for the name, parameter list, body, generic parameters, and modifier tokens.

## Control Flow
The assist only triggers on the function name. It verifies the function is nested inside an item body whose ancestor item is a function, static, or const. It rejects generic nested functions and functions marked `async`, `const`, or `unsafe`. The replacement strips parentheses from the parameter list text, converts the function body to text, ensures a trailing semicolon is present in the replacement when needed, and replaces the entire function item with a closure binding.

## Dependencies
Dependencies are intentionally light: `ide_db::assists::AssistId`, syntax AST traits, and `SyntaxKind` for semicolon detection. Unlike many handlers in this group, it does not use HIR type information or usage search.

## Integration Points
The assist is registered as `AssistId::refactor_rewrite("convert_nested_function_to_closure")`. It is a single-range textual replacement inside the current file and is tested through the shared assist test utilities.

## Risks
Because the replacement is text-based, it does not preserve return type annotations explicitly; closure return type inference must accept the body. Generic, async, const, and unsafe functions are rejected to avoid semantic changes that a simple closure cannot represent. It does not update call sites, which is usually fine because the binding name remains the same but can matter for recursion or function item coercions.

## Test/Build Signals
Tests verify the normal conversion, conversion when the local function already has a semicolon, non-applicability for top-level functions, non-applicability when the cursor is not on the name, rejection of generic functions, and rejection of modifier-bearing functions.
