# Research: sources/rust-clippy/clippy_lints/src/floating_point_arithmetic/mod.rs

**Purpose:** Declares `IMPRECISE_FLOPS` and `SUBOPTIMAL_FLOPS` and dispatches floating-point expression patterns to detector submodules.

**Important APIs/Data Structures:** `FloatingPointArithmetic` is a late lint pass declared for both lint IDs. It imports detector modules `custom_abs`, `expm1`, `hypot`, `ln1p`, `log_base`, `log_division`, `mul_add`, `powf`, `powi`, and `radians`, plus shared `lib`.

**Control Flow:** `check_expr` exits in const contexts because the suggested methods are not const. For method calls, it requires a floating-point receiver, std availability, and an impl method resolution, then dispatches by method name (`ln`, `log`, `powf`, `powi`, `sqrt`). For non-method expressions, it runs expression detectors, with std-gated detectors separated from `radians`.

**Dependencies:** Uses Clippy helpers for const/no-std checks, method resolution, and rustc HIR expressions.

**Integration Points:** This is the coordination point for all listed floating-point arithmetic detector files. It enforces shared preconditions such as non-const and std availability.

**Risks:** Parent gating determines which child checks run; an overly strict method-resolution guard can suppress valid detections, while missing gating could suggest unavailable APIs.

**Test/Build Signals:** Tests should cover const contexts, no-std crates, method dispatch for each supported method, non-method expression dispatch, and overlap between detectors.
