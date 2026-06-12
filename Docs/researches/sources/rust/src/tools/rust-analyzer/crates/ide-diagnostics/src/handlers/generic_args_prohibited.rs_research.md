# Research: sources/rust/src/tools/rust-analyzer/crates/ide-diagnostics/src/handlers/generic_args_prohibited.rs

## Purpose
This file reports generic arguments supplied to entities that cannot accept them and offers a fix to remove the invalid arguments.

## Important APIs/Data Structures
`generic_args_prohibited` consumes `hir::GenericArgsProhibited`. `describe_reason` maps `GenericArgsProhibitedReason` to messages. `fixes` computes deletion ranges for either a syntax node or a generic parameter list and returns an `Assist`.

## Control Flow
The main handler builds rustc hard error `E0109`, marks it stable, and attaches fixes. The fix converts the HIR pointer to syntax, computes a removal range that includes `::` and return-type syntax for function-like generic arguments when needed, then creates `TextEdit::delete`.

## Dependencies
It uses `either::Either`, `hir::GenericArgsProhibitedReason`, `ide_db::assists::Assist`, `SourceChange`, `TextEdit`, and syntax AST/range APIs.

## Integration Points
This renderer is part of type-lowering diagnostics. The generated source change integrates with IDE quick fixes and must handle type paths, turbofish forms, primitive types, modules, locals, statics, constants, and enum variants.

## Risks
Deletion-range calculation is subtle for `::<...>`, bare `<...>`, and function-style generic arguments like `bool(i32) -> i64`. Incorrect ranges could leave invalid punctuation or remove too much syntax. The enum-variant reason has a special message because generics can appear on either enum or variant but not both.

## Test/Build Signals
The file has broad tests for primitives, modules, type parameters, function-like generic args, signatures, fields, generics, associated items, and quick-fix deletion cases.
