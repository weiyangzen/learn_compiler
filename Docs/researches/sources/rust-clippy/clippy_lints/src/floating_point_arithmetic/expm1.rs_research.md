# Research: sources/rust-clippy/clippy_lints/src/floating_point_arithmetic/expm1.rs

**Purpose:** Detects `x.exp() - 1.0` patterns and suggests `x.exp_m1()` under `IMPRECISE_FLOPS`.

**Important APIs/Data Structures:** Uses HIR binary expressions, method calls, rustc symbol `exp`, `ConstEvalCtxt`, float constants, and `Sugg`.

**Control Flow:** `check` matches subtraction where the left side is a floating-point `.exp()` call and the right side const-evaluates to `1.0`. It also confirms the receiver type is floating point before emitting a replacement suggestion.

**Dependencies:** Uses Clippy const evaluation and diagnostics, rustc HIR expressions, and the parent module's `IMPRECISE_FLOPS`.

**Integration Points:** Invoked by `floating_point_arithmetic/mod.rs` for non-method expression checks when std is available.

**Risks:** Only the exact `exp() - 1` shape is detected; related forms with other constants are intentionally TODO.

**Test/Build Signals:** Tests should cover f32/f64 constants, non-one RHS, nonfloating receivers, parenthesized receivers, and applicability of the suggested receiver snippet.
