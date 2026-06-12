# Research: sources/rust-clippy/clippy_lints/src/eta_reduction.rs

**Purpose:** Implements `REDUNDANT_CLOSURE` and `REDUNDANT_CLOSURE_FOR_METHOD_CALLS`, replacing closures that only forward arguments with direct function or method references.

**Important APIs/Data Structures:** Core logic is in `check_closure`. Helpers include `check_inputs`, `check_sig`, `has_late_bound_to_non_late_bound_regions`, and `ty_has_static`. It uses closure signatures, fn signatures, adjustment data, generic args, local-use analysis, and snippet extraction.

**Control Flow:** `check_expr` tests call and method-call arguments for closures. `check_closure` accepts only simple inferred closures with default return type and no macro-generated body, except `|| vec![]` which becomes `Vec::new`. For function calls, it verifies parameter forwarding, no unsafe/track-caller issues, compatible signatures and regions, no problematic generic/static cases, and Fn trait implementation. For method calls, it builds `Type::method` suggestions when parameters forward exactly.

**Dependencies:** Uses many Clippy utilities for snippets, no-std detection, method type paths, usage analysis, and type adjustments, plus rustc inference and trait-selection APIs.

**Integration Points:** Hooks into call-site expressions and operates on closure arguments only. It integrates with `alloc` vs `std` choice for `Vec::new` under no-std.

**Risks:** Direct function replacement can change caller location for `#[track_caller]`, region binding, closure consumption, or generic lifetime requirements, so numerous guards exist. This remains a high-complexity suggestion lint.

**Test/Build Signals:** Tests should cover function pointers, fn defs, closures, method references, `track_caller`, unsafe fns, adjusted arguments, mutable closures used later, no-std vec, static lifetime output, generic parameters, and async fn trait limitations.
