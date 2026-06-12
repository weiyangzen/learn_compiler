# Research: sources/rust-clippy/clippy_lints/src/floating_point_arithmetic/powi.rs

**Purpose:** Detects `x.powi(2)` used in add/sub expressions and suggests `.mul_add()` under `SUBOPTIMAL_FLOPS`.

**Important APIs/Data Structures:** Uses const evaluation for integer exponent `2`, parent and grandparent expression lookup, HIR binary expression analysis, and `Sugg`.

**Control Flow:** `check` only proceeds for `.powi(2)` with a parent expression. It skips cases where the grandparent is a `sqrt` over a hypotenuse pattern. If the parent is addition or subtraction, it suggests `receiver.mul_add(receiver, other_addend)`, negating operands when the original operation subtracts the squared expression or addend.

**Dependencies:** Uses Clippy const evaluation, parent-expression helper, `hypot::detect`, and `SUBOPTIMAL_FLOPS`.

**Integration Points:** Called by the parent module for floating-point `.powi()` calls. It cooperates with the hypotenuse detector to avoid overlapping diagnostics.

**Risks:** The suggestion is only for exponent 2 and only when immediately part of add/sub. Parent/operand identity handling must preserve subtraction polarity.

**Test/Build Signals:** Tests should cover `powi(2) + y`, `y + powi(2)`, subtraction on both sides, non-2 exponents, hypotenuse suppression, and nested expressions.
