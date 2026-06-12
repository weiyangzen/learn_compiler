# Research: sources/rust-clippy/clippy_lints/src/equatable_if_let.rs

**Purpose:** Implements `EQUATABLE_IF_LET`, suggesting equality or `matches!` for simple `if let`-style pattern checks.

**Important APIs/Data Structures:** Helpers include `is_unary_pattern`, `is_structural_partial_eq`, and `contains_type_mismatch`. It inspects `ExprKind::Let`, HIR patterns, pattern adjustments, and trait implementation of `PartialEq`.

**Control Flow:** `check_expr` matches let expressions with unary, nonbinding patterns outside macro expansions. It compares initializer and pattern types. If `PartialEq` is structurally implemented, no pattern reference mismatch exists, and the context is not const, it suggests `expr == pattern`; otherwise it suggests `matches!(expr, pattern)`.

**Dependencies:** Uses Clippy type helpers, snippet helpers, const-context detection, rustc HIR patterns, and lint context.

**Integration Points:** Intended for let-chain/if-let condition expressions where `ExprKind::Let` appears in HIR.

**Risks:** Equality suggestions are rejected in const contexts because trait method calls are not generally stable there. Pattern adjustments for references can make equality invalid, so the mismatch scan is important.

**Test/Build Signals:** Tests should cover literals, tuple/struct patterns, refs, or-patterns, binding/wildcard rejection, const contexts, macro spans, and fallback to `matches!`.
