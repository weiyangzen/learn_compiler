# Research: sources/rust/compiler/rustc_middle/src/middle/region.rs

## Purpose
This file defines the `ScopeTree`, the compiler's lexical/temporary region hierarchy used to describe where variables and temporaries live before MIR borrow checking.

## Important APIs/Data Structures
`Scope` combines an HIR local id with `ScopeData`. `ScopeData` distinguishes node scopes, call-site and argument scopes, destruction scopes, `if`/guard scopes, edition-2024 rescope variants, and `Remainder(FirstStatementIndex)`. `FirstStatementIndex` indexes suffix scopes within blocks. `ScopeTree` stores the optional root body, parent map, variable scope map, extended temporary scopes, and backwards-incompatible scope map. `TempLifetime` reports a temporary's drop scope and optional future-edition scope.

## Control Flow
`Scope::span` resolves a scope to a HIR span and adjusts `Remainder` spans to start at the indexed statement. `record_scope_parent`, `record_var_scope`, and `record_extended_temp_scope` populate maps with assertions. `is_subscope_of` walks parents until it finds the superscope or reaches the root. `default_temporary_scope` walks enclosing scopes until a destruction, rescope, or match-guard scope is found while tracking backwards-incompatible shortening. `temporary_scope` first checks explicit lifetime extension, then falls back to the default temporary scope for the expression node.

## Dependencies
The file depends on HIR ids/nodes/blocks, `FxIndexMap`, `UnordMap`, spans, tracing, `TyCtxt`, and `span_bug!`. It encodes values for query storage using rustc derives.

## Integration Points
HIR region analysis populates `ScopeTree`; MIR lowering uses `temporary_scope` and `var_scope` to schedule drops and lifetimes. Borrow checking later consumes the resulting MIR lifetimes. Clippy uses `is_subscope_of`.

## Risks
Temporary lifetime rules are subtle and edition-sensitive. Wrong parent links or extended temp scopes alter drop order and borrow-check results. `default_temporary_scope` panics with `span_bug!` if no enclosing temporary scope exists. `Remainder` span adjustment must handle macro-generated spans conservatively.

## Test/Build Signals
Borrow-check, temporary lifetime, drop order, edition migration, if-let rescope, match guard, block suffix, and macro span tests validate behavior. Debug tracing is available for scope recording and traversal diagnostics.
