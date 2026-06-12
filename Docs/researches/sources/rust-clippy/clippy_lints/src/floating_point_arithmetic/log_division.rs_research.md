# Research: sources/rust-clippy/clippy_lints/src/floating_point_arithmetic/log_division.rs

**Purpose:** Detects `x.logN() / y.logN()` and suggests `x.log(y)` under `SUBOPTIMAL_FLOPS`.

**Important APIs/Data Structures:** Helper `are_same_base_logs` recognizes matching `ln`, `log2`, `log10`, or `log` calls with equivalent base arguments. It uses `eq_expr_value` and syntax context.

**Control Flow:** `check` matches division expressions. If both sides are method calls with the same logarithm base, it extracts their receivers and emits a `.log(other)` suggestion.

**Dependencies:** Uses rustc HIR binary/method-call APIs, Clippy expression equivalence and snippet suggestions, and `SUBOPTIMAL_FLOPS`.

**Integration Points:** Called by the parent module for non-method expressions when std is available.

**Risks:** The lint focuses on clarity and does not reason about numerical edge cases beyond matching log bases. It requires both sides to be direct method calls.

**Test/Build Signals:** Tests should cover `ln`, `log2`, `log10`, `log(base)`, mismatched bases, equivalent base expressions, and suggestion parentheses.
