# Research: sources/rust-clippy/clippy_lints/src/floating_point_arithmetic/log_base.rs

**Purpose:** Detects `.log(base)` calls with base 2, 10, or e and suggests specialized `.log2()`, `.log10()`, or `.ln()` under `SUBOPTIMAL_FLOPS`.

**Important APIs/Data Structures:** Helper `get_specialized_log_method` const-evaluates the base expression in the call syntax context and compares against f32/f64 constants.

**Control Flow:** `check` receives a `.log()` method call. If the first argument is a recognized constant base, it builds a receiver snippet and emits the specialized method suggestion.

**Dependencies:** Uses Clippy const evaluation, `Sugg`, rustc HIR expressions, and standard f32/f64 mathematical constants.

**Integration Points:** Called from `floating_point_arithmetic/mod.rs` for floating-point `.log()` method calls.

**Risks:** Floating constant equality is exact for the supported constants; equivalent computed constants may not be recognized unless const evaluation yields the exact value.

**Test/Build Signals:** Tests should cover base 2, base 10, `E`, nonconstant bases, f32/f64 constants, and receiver snippets requiring parentheses.
