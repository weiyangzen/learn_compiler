# Research: sources/rust/src/tools/rust-analyzer/crates/ide-db/src/active_parameter.rs

## Purpose
This module provides utilities for determining the callable or generic definition associated with a cursor position and identifying the active parameter or generic argument index. It backs IDE features such as signature help and parameter-aware completions.

## Important APIs/data structures
`ActiveParameter<'db>` stores the active parameter `ty: hir::Type<'db>` and optional source `InFile<Either<ast::SelfParam, ast::Param>>`. Public entry points are `ActiveParameter::at_token`, `ActiveParameter::at_arg`, `ident`, `attrs`, `callable_for_token`, `callable_for_arg_list`, `callable_for_node`, and `generic_def_for_node`. The helper `into_comma` converts syntax tokens or error-node first tokens into comma tokens.

## Control flow
`at_token` and `at_arg` resolve the relevant callable plus active argument index, then call `from_signature_and_active_parameter`. That function validates the index against `hir::Callable::params`, records a coverage hit for too many arguments, extracts the parameter type, and maps the HIR parameter back to source. `callable_for_token` walks ancestors to find a `CallableExpr` whose argument list contains the token offset. `callable_for_node` resolves either a call expression or method call through `Semantics`, then counts commas in the argument list up to the cursor. `generic_def_for_node` resolves the parent path segment or method call, maps it to `hir::GenericDef`, handles enum variants by returning the parent enum plus variant, and counts active generic arguments by commas.

## Dependencies
The module depends on `hir::{Semantics, Type, Callable, GenericDef}`, syntax AST nodes and tokens, `parser::T` for comma matching, `span::TextSize`, `either::Either`, and `RootDatabase`. It uses `match_ast!` for parent classification and `cov_mark` for the too-many-arguments path.

## Integration points
This code is a shared `ide-db` utility for higher-level IDE features needing callable signatures or generic argument context. It integrates syntax traversal with semantic resolution and source mapping, bridging incomplete user code to HIR-level type and parameter data.

## Risks
The active parameter calculation is comma-count based, so syntax recovery around missing or extra commas can affect results. Error-node handling in `into_comma` is important for incomplete code. Generic resolution intentionally returns `None` for associated type args and many non-generic path resolutions; callers must tolerate that. Method-call generic arguments and enum variant constructors require distinct handling that can regress with HIR API changes.

## Test/build signals
Direct signals come from IDE features that call these helpers, especially signature help and completion tests involving call arguments or generic argument lists. The `too_many_arguments` coverage mark is a specific regression signal for out-of-range active argument handling. Build signals include successful compilation against `hir`, `syntax`, `parser`, and `span` APIs.
