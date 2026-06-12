# Research: sources/rust-clippy/clippy_lints/src/floating_point_arithmetic/powf.rs

**Purpose:** Detects `.powf()` calls that can use specialized exponential, root, or integer-power methods.

**Important APIs/Data Structures:** `get_integer_from_float_constant` converts safe whole-number float constants to `i32`. `check` const-evaluates the receiver and exponent and emits either `SUBOPTIMAL_FLOPS` or `IMPRECISE_FLOPS`.

**Control Flow:** First, constant receivers `E` and `2.0` are rewritten as `arg.exp()` or `arg.exp2()`. Second, constant exponent `1/2` suggests `.sqrt()`, `1/3` suggests `.cbrt()`, and safe whole-number exponents suggest `.powi(n)`.

**Dependencies:** Uses Clippy const evaluation, numeric literal formatting, `Sugg`, shared receiver suggestion preparation, and f32/f64 constants.

**Integration Points:** Called by the parent module for floating-point `.powf()` method calls.

**Risks:** Integer extraction is bounded to avoid lossy/ambiguous float-to-int conversion. Exact float comparisons mean some mathematically equivalent expressions may be missed.

**Test/Build Signals:** Tests should cover base `E`, base `2`, square/cube roots, integer exponents, out-of-range whole floats, nonconstant exponents, and f32/f64 behavior.
