# Research: sources/rust-clippy/clippy_lints/src/floating_point_arithmetic/custom_abs.rs

**Purpose:** Detects manual absolute-value patterns and suggests `.abs()` or `-.abs()` under `SUBOPTIMAL_FLOPS`.

**Important APIs/Data Structures:** Helpers `is_testing_positive`, `is_testing_negative`, `is_zero`, and `are_negated` analyze comparison conditions and opposite-sign branches. It uses `higher::If`, `peel_blocks`, `eq_expr_value`, const evaluation, and `Sugg`.

**Control Flow:** `check` matches `if` expressions with an else branch. It peels branch blocks, verifies the branch expressions are negations of the same value, then determines whether the condition tests the value positive or negative. It emits a suggestion to use `x.abs()` or `-x.abs()` depending on branch polarity.

**Dependencies:** Depends on rustc HIR expression kinds, Clippy const evaluation, expression equivalence, and `SUBOPTIMAL_FLOPS` from the parent module.

**Integration Points:** Called from `floating_point_arithmetic/mod.rs` for non-method expressions when not in no-std and not const context.

**Risks:** Pattern matching is exact and may miss semantically equivalent custom abs implementations. Const-evaluated zero and syntax context checks reduce false positives.

**Test/Build Signals:** Tests should cover positive/negative comparisons, `>`/`>=`/`<`/`<=`, integer and float zero literals, branch polarity, nested blocks, and non-equivalent branch expressions.
