# Research: sources/rust-clippy/clippy_lints/src/floating_point_arithmetic/radians.rs

**Purpose:** Detects manual degree/radian conversions using multiplication by `180` or `PI` followed by division and suggests `.to_degrees()` or `.to_radians()`.

**Important APIs/Data Structures:** Uses HIR binary division and multiplication, `ConstEvalCtxt`, f32/f64 `PI`, `Sugg`, and rustc AST literal inspection to suffix unsuffixed float literals.

**Control Flow:** `check` matches `(x * C) / D`. If `C` is 180 and `D` is PI, it suggests `x.to_degrees()`. If `C` is PI and `D` is 180, it suggests `x.to_radians()`. For unsuffixed float literal receivers, it appends `_f64` or `0_f64` after a trailing decimal point to make the method call valid.

**Dependencies:** Uses Clippy const evaluation and diagnostics, rustc HIR/AST expressions, and `SUBOPTIMAL_FLOPS`.

**Integration Points:** Called by the parent module for non-method expressions even when the std-gated detectors are skipped.

**Risks:** Only one syntactic multiplication/division arrangement is detected. Constant comparisons are exact and TODO notes mention near-constant forms are not handled.

**Test/Build Signals:** Tests should cover both conversion directions, f32/f64 constants, unsuffixed literals with and without trailing decimal, nonmatching constants, and parenthesized receivers.
