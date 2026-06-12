# Research: sources/rust/compiler/rustc_expand/src/build.rs

## Purpose

`build.rs` adds AST construction helpers to `ExtCtxt`. These methods are used by built-in macros and expansion code that need to synthesize Rust AST nodes with consistent dummy node ids, spans, hygiene-aware paths, attributes, token absence, and standard-library paths.

## Important APIs/Data Structures

- Path helpers: `path()`, `path_ident()`, `path_global()`, and `path_all()` construct `ast::Path` values with optional global roots and optional generic arguments.
- Macro helper: `macro_call()` builds an `ast::MacCall` with delimiter span and token stream.
- Type helpers: `ty()`, `ty_infer()`, `ty_path()`, `ty_ident()`, `ty_ref()`, `ty_ptr()`, and `ty_mt()` create common type nodes.
- Generic helpers: `typaram()`, `lifetime_param()`, `const_param()`, `trait_ref()`, `poly_trait_ref()`, `trait_bound()`, `lifetime()`, and `lifetime_static()`.
- Statement/block helpers: `stmt_expr()`, `stmt_let()`, `stmt_let_ty()`, `stmt_let_type_only()`, `stmt_semi()`, `stmt_local()`, `stmt_item()`, `block_expr()`, and `block()`.
- Expression helpers: `expr()`, path/call/method/binary/unary/address/block/match/if/closure constructors, literal constructors, array/tuple helpers, `expr_some()`, `expr_none()`, `expr_ok()`, `expr_try()`, and `expr_unreachable()`.
- Pattern helpers: `pat()`, `pat_wild()`, `pat_lit()`, `pat_ident()`, `pat_ident_binding_mode()`, path, tuple struct, struct, tuple, and option patterns.
- Item and attribute helpers: `item()`, `item_static()`, `item_const()`, `attr_word()`, `attr_name_value_str()`, `attr_nested_word()`, and `attr_nested()`.

## Control Flow

All functions are methods on `ExtCtxt`, so callers have access to the current expansion context and session. Most helpers allocate an AST node, assign `ast::DUMMY_NODE_ID`, set `tokens: None`, and use the caller-provided span for diagnostics and hygiene.

Path construction is the base for many other helpers. `path_all()` optionally inserts a root segment for global paths unless the first identifier is a path-segment keyword, normalizes segment spans to the requested span, and attaches angle-bracketed generic arguments to the final segment.

Expression, statement, pattern, type, and item helpers compose each other. For example, `expr_try()` constructs a `match` over `Result`, using `std_path()` from `base.rs` to build `$crate`-style standard library paths, then creates `Ok` and `Err` patterns/expressions and two arms. `expr_unreachable()` builds a macro call expression to `std::unreachable!()`.

Attribute helpers obtain fresh attribute ids from `self.sess.psess.attr_id_generator` and delegate to `rustc_ast::attr` constructors. They create outer, safe attributes by default unless the provided `AttrItem` already encodes details.

## Dependencies

The file depends on `rustc_ast` for all AST node kinds and token/literal helpers, `rustc_span` for identifiers, spans, and symbols, `thin_vec` for AST vectors, and `crate::base::ExtCtxt`. It also relies on `ExtCtxt::std_path()` and `path_global()` to create standard-library paths that preserve macro hygiene.

## Integration Points

- Built-in macro expanders use these helpers to return `MacEager` or other `MacResult` AST nodes without manually filling every field.
- `expand.rs` and placeholder recovery rely on synthesized nodes eventually receiving real node ids during monotonic expansion.
- Attribute helpers integrate with parser/session attribute id generation, so synthesized attributes participate in the normal attribute pipeline.
- Standard-library path helpers integrate with hygiene by using `$crate` with def-site context from the active expansion.

## Risks

- Helpers set `DUMMY_NODE_ID`; callers must ensure generated nodes pass through id assignment before lowering phases that require stable node ids.
- Many helpers set `tokens: None`; token-based proc macros that later need exact source tokens may require fake token streams or collected tokens elsewhere.
- Span reuse is convenient but can degrade diagnostics if callers pass overly broad or dummy spans.
- `path_all()` asserts that at least one identifier is present, so callers must validate path inputs.
- `expr_try()` expands to explicit `Result` matching and `return`, so it is only appropriate in contexts where that control flow is intended.
- `item()` creates inherited visibility by default. Callers producing public or restricted items must adjust visibility separately.

## Test/Build Signals

- Normal `rustc_expand` compilation catches AST shape drift when `rustc_ast` fields change.
- UI tests for built-in macro expansions, derive expansions, and generated diagnostics indirectly validate these constructors.
- Tests involving generated `Option`, `Result`, `unreachable!`, const/static items, and synthetic attributes provide coverage for path hygiene and standard-library references.
- AST pretty-printing or token roundtrip tests can reveal missing spans, missing tokens, or malformed path/generic construction.
