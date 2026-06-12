# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/replace_turbofish_with_explicit_type.rs

## Purpose
This handler moves a single turbofish type argument from a call initializer into an explicit `let` type annotation. It converts forms like `let a = make::<i32>();` to `let a: i32 = make();`, or replaces `let a: _ = make::<i32>();` with `let a: i32 = make();`.

## Important APIs/Data Structures
The entry point is `replace_turbofish_with_explicit_type(acc, ctx)`. The helper `generic_arg_list` finds turbofish generic arguments on call expressions, method calls, and wrapped await/try expressions. It uses `ast::LetStmt`, `ast::Expr`, `ast::GenericArgList`, `ast::GenericArg`, `ast::Type::InferType`, `TextRange`, and `hir::HirDisplay`.

## Control Flow
The assist requires the cursor to be within a `let` statement initializer up to the turbofish range. It extracts the generic argument list, verifies the turbofish has exactly one argument, and attempts to display the semantic return type of the initializer. If type information is unknown, it falls back to the turbofish argument text. If the `let` statement has no explicit type, it inserts `: <type>` after the pattern and deletes the turbofish. If the `let` has `_` as its type, it replaces `_` and deletes the turbofish. Other explicit types are rejected.

## Dependencies
The handler depends on semantic type inference and `HirDisplay` for accurate source-code type display. It also depends on syntax structure for detecting the exact `::<...>` range and for distinguishing unsupported initializer shapes with coverage markers.

## Integration Points
The assist registers as `replace_turbofish_with_explicit_type`. It integrates with rust-analyzer's display target through the current module, allowing inferred return types to be rendered in source form when available.

## Risks
The code comments note that it does not prove the turbofish argument directly corresponds to the function return value. Calls with multiple generic arguments are rejected. Fallback to textual turbofish type can be less accurate than semantic return type display. Cursor range checks are important to avoid triggering elsewhere in the `let` statement.

## Test/Build Signals
Tests cover plain function calls, method calls, target ranges, non-applicable positions, underscore replacement, fallback when type information is unavailable, await/try wrappers, and rejection of non-call or multi-argument cases.
