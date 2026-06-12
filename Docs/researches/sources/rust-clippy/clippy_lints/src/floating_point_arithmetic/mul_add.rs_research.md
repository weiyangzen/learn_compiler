# Research: sources/rust-clippy/clippy_lints/src/floating_point_arithmetic/mul_add.rs

**Purpose:** Detects floating-point multiply-add or multiply-subtract expressions and suggests `.mul_add()` under `SUBOPTIMAL_FLOPS`.

**Important APIs/Data Structures:** Helper `is_float_mul_expr` recognizes floating-point multiplication. `check` handles binary `+`/`-` and assignment `+=`/`-=`. It uses `get_parent_expr`, `has_ambiguous_literal_in_expr`, `Sugg`, and shared `prepare_receiver_sugg`.

**Control Flow:** The detector identifies one side as a float multiplication and the other as the addend/target. It skips expressions that are part of a `sqrt` hypotenuse pattern and avoids ambiguous literal inference cases. It emits `recv.mul_add(arg1, arg2)` or assignment-form replacement, negating arguments for subtraction as needed.

**Dependencies:** Uses rustc HIR binary/assign-op expressions, Clippy parent-expression and ambiguity helpers, and `SUBOPTIMAL_FLOPS`.

**Integration Points:** Called by the parent module for non-method expressions under std. It consults `hypot::detect` to avoid competing suggestions.

**Risks:** Rewrites can affect rounding semantics because `mul_add` is fused; this lint frames that as more accurate. Ambiguous literals are skipped to avoid type inference regressions.

**Test/Build Signals:** Tests should cover addition, subtraction, add-assign, sub-assign, multiplication on either side, ambiguous literals, hypotenuse suppression, and receiver literal suffixing.
