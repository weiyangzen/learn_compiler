# Research: sources/rust-clippy/clippy_lints/src/floating_point_arithmetic/hypot.rs

**Purpose:** Detects square-rooted sums of squares and suggests `.hypot()` under `IMPRECISE_FLOPS`.

**Important APIs/Data Structures:** `detect` analyzes receiver expressions for `x * x + y * y` or `x.powi(2) + y.powi(2)`. It uses `eq_expr_value`, const evaluation for integer exponent `2`, and `Sugg`.

**Control Flow:** `check` runs `detect` against the receiver of a `.sqrt()` call. When detection succeeds, it emits a suggestion such as `x.hypot(y)`.

**Dependencies:** Uses rustc HIR binary and method-call patterns, Clippy const evaluation, expression equivalence, and `IMPRECISE_FLOPS`.

**Integration Points:** Called by the parent module for floating-point `.sqrt()` method calls. Other detectors call `detect` to avoid issuing `mul_add` suggestions inside a more appropriate `hypot` pattern.

**Risks:** It assumes exact syntactic add/multiply or powi forms and does not reassociate expressions. The detector currently accepts the expression shape, while the parent call path establishes floating-point context.

**Test/Build Signals:** Tests should cover multiplication and `powi(2)` forms, reversed operands, nonmatching exponents, nested sqrt calls, and interactions with `mul_add`/`powi` detectors.
