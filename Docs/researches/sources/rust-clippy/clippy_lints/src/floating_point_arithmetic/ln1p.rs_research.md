# Research: sources/rust-clippy/clippy_lints/src/floating_point_arithmetic/ln1p.rs

**Purpose:** Detects `(1.0 + x).ln()` and `(x + 1.0).ln()` patterns and suggests `x.ln_1p()` under `IMPRECISE_FLOPS`.

**Important APIs/Data Structures:** Uses HIR binary add expressions, `ConstEvalCtxt`, float constants, and shared `prepare_receiver_sugg`.

**Control Flow:** `check` examines the receiver of an `.ln()` call. If one side of an addition const-evaluates to `1.0`, it selects the other side as the receiver and emits an `ln_1p` suggestion.

**Dependencies:** Uses rustc HIR expression patterns, Clippy const evaluation, diagnostics, and `IMPRECISE_FLOPS`.

**Integration Points:** Called by the parent module for floating-point `.ln()` method calls under std and non-const conditions.

**Risks:** Only exact addition with `1.0` is detected. Broader `(x + y).ln()` transforms are left as TODO.

**Test/Build Signals:** Tests should cover both operand orders, f32/f64 one constants, non-one additions, literal receiver suffixing, and nonfloating contexts filtered by the parent.
