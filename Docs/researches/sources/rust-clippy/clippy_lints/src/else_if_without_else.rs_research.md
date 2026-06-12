# Research: sources/rust-clippy/clippy_lints/src/else_if_without_else.rs

**Purpose:** Implements `ELSE_IF_WITHOUT_ELSE`, a restriction lint requiring an `else` block after an `else if` chain.

**Important APIs/Data Structures:** Uses AST `ExprKind::If` in an `EarlyLintPass` and emits with `span_lint_and_then`.

**Control Flow:** `check_expr` matches an `if` expression with an `else` expression that is itself an `if` with no final `else`. It skips external macro spans and emits on the trailing `else if` span with help to add an `else` block.

**Dependencies:** Depends on rustc AST early lint APIs and `clippy_utils::diagnostics`.

**Integration Points:** Runs syntactically before type checking and is suitable for coding-standard enforcement.

**Risks:** It does not inspect block contents or semantic exhaustiveness; it only checks syntax shape.

**Test/Build Signals:** Tests should cover simple `else if`, chains with final `else`, macro-generated conditionals, and nested independent `if` expressions.
