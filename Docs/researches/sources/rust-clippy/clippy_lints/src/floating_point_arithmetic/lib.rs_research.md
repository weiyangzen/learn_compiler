# Research: sources/rust-clippy/clippy_lints/src/floating_point_arithmetic/lib.rs

**Purpose:** Provides shared suggestion preparation for floating-point arithmetic lints.

**Important APIs/Data Structures:** The only helper is `prepare_receiver_sugg`, returning a `Sugg`. It inspects unary negation, expression type, literal kind, and unsuffixed float literal text.

**Control Flow:** The helper builds a HIR suggestion for a receiver, peels a leading unary minus for literal typing checks, and if the receiver is an unsuffixed float literal, appends a concrete float suffix and a missing trailing zero after literals like `2.`. The final suggestion is parenthesized if needed.

**Dependencies:** Uses `clippy_utils::sugg::Sugg`, rustc AST literal kinds, HIR expressions, and typeck float types.

**Integration Points:** Used by sibling detectors such as `ln1p`, `mul_add`, and `powf` to keep method-call suggestions valid for unsuffixed literals.

**Risks:** Suggestion validity depends on correctly preserving negative literals and parentheses. It only handles float literal suffixing, not broader type inference issues.

**Test/Build Signals:** Tests should cover unsuffixed literals, literals ending in `.`, negative literals, nonliteral receivers, and expressions requiring parentheses.
