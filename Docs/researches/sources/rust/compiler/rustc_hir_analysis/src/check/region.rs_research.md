# Research: sources/rust/compiler/rustc_hir_analysis/src/check/region.rs

## Purpose

`region.rs` builds the per-body `ScopeTree` used by later region and borrow-checking stages. It records lexical parent scopes, variable lifetimes, destruction scopes, temporary scopes, extended temporary lifetimes, and edition-sensitive tail-expression drop-order metadata from HIR bodies.

## Important APIs and Data Structures

- Query provider: `region_scope_tree(tcx, def_id) -> &ScopeTree`.
- Visitor state: `ScopeResolutionVisitor { tcx, scope_tree, cx, extended_super_lets }`.
- Context state: `Context { var_parent, parent }`.
- Scope construction helpers: `record_var_lifetime`, `resolve_block`, `resolve_cond`, `resolve_arm`, `resolve_pat`, `resolve_stmt`, `resolve_expr`, `resolve_local`, and `record_subexpr_extended_temp_scopes`.
- `LetKind` distinguishes regular `let` statements from `super let` statements.
- Visitor methods record `ScopeData::CallSite`, `Arguments`, `Node`, `Destruction`, `Remainder`, `MatchGuard`, `IfThen`, and `IfThenRescope` scopes.

## Control Flow

`region_scope_tree` redirects closure or nested body requests to the typeck root, then creates a visitor for the owner body. The visitor enters call-site and argument scopes for each body, records parameter binding lifetimes for functions and closures, and resolves the body expression or initializer-like body depending on owner kind.

Blocks create node/destruction scopes and per-statement remainder scopes for let bindings. Let-else temporarily restores the previous context while resolving the else block. Expressions create node scopes and optional destruction scopes; conditionals, loops, short-circuit operators, closures, drop-temp wrappers, and assignment operators receive special traversal to reflect execution and drop order. Local initializers implement the temporary lifetime extension grammars for borrow expressions, ref-binding patterns, rvalue/place expressions, and `super let`.

## Dependencies

The file depends on HIR expression, pattern, statement, block, arm, constructor, and body APIs; `rustc_middle::middle::region` types such as `Scope`, `ScopeData`, `ScopeTree`, and `FirstStatementIndex`; lint IDs for `TAIL_EXPR_DROP_ORDER`; source edition checks; and `TyCtxt` body-owner queries. It uses HIR intravisit for default traversal where no custom ordering is needed.

## Integration Points

`mod.rs` registers `region_scope_tree` as a query provider. The produced `ScopeTree` is consumed by later type checking, THIR/MIR construction, temporary cleanup placement, and borrow checking. The file also records `backwards_incompatible_scope` entries for Rust 2024 tail-expression drop-order linting and models `super let` extension behavior so temporary scopes line up with later lowering.

## Risks

Scope construction is tightly coupled to HIR traversal and evaluation/drop order. Incorrect termination decisions can drop temporaries too early or too late, especially in block tail expressions, let-chains, match guards, short-circuit operators, and `DropTemps`. `super let` extension uses side state keyed by pattern local IDs, so parent/child initializer interactions are fragile. Edition-specific tail-expression behavior and the `TAIL_EXPR_DROP_ORDER` lint path must remain synchronized with language semantics. Assignment operator traversal intentionally chooses an order despite overload differences, which is a documented approximation.

## Test and Build Signals

Relevant signals include borrow-check and drop-order UI tests for temporary lifetime extension, ref-binding lets, borrowed rvalue initializers, let-else, match guards, short-circuit let chains, closures, inline consts, `super let`, Rust 2024 tail-expression drop order, and constant initializer temporary scopes. Build signals include successful query provider registration and no mismatches between this visitor's manual block traversal and HIR `intravisit` expectations.
