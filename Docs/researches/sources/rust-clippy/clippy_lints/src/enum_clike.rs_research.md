# Research: sources/rust-clippy/clippy_lints/src/enum_clike.rs

**Purpose:** Implements `ENUM_CLIKE_UNPORTABLE_VARIANT`, warning on `repr(isize/usize)` C-like enum discriminants that fit on 64-bit but not 32-bit targets.

**Important APIs/Data Structures:** Uses HIR enum variants, discriminant anonymous constants, `const_eval_poly`, `mir_to_const`, rustc integer type utilities, and ADT representation discriminant type.

**Control Flow:** The pass exits unless compiling for a 64-bit pointer width. For each enum variant with an explicit discriminant, it evaluates the constant, derives the actual discriminant integer type, and lints `isize` values outside `i32` range or `usize` values above `u32::MAX`.

**Dependencies:** Depends on rustc const evaluation, type representation APIs, and Clippy diagnostics.

**Integration Points:** Tied to target data layout, so it only warns when a portability issue could be hidden by the current 64-bit build.

**Risks:** Only explicit discriminants are checked. Const-eval failures are skipped. Behavior depends on correct representation type extraction.

**Test/Build Signals:** Tests should cover `repr(isize)`, `repr(usize)`, in-range and out-of-range discriminants, non-64-bit target behavior, and enum-valued discriminant expressions.
