# Research: sources/rust/src/tools/miri/tests/fail/unaligned_pointers/promise_alignment_zero.rs

## Purpose
This failing test exercises Miri alignment checks for references, raw pointers, atomics, packed fields, dynamic alignment, and promised alignment metadata. The expected diagnostic centers on alignment must be a power of 2. Key exercised mechanisms include unsafe, ptr, and align.

## Important APIs/data structures
Declared items: `fn main()`. Important exercised APIs/constructs: `unsafe`, `ptr`, and `align`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `utils::miri_promise_symbolic_alignment`, `as_ptr`, and `cast`. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: `path module utils from ../../utils/mod.rs`, and `mod utils`. Crate/item attributes include `path = "../../utils/mod.rs"`. Semantic dependencies include `unsafe`, `ptr`, and `align`.

## Integration points
Miri compiletest fail harness and stderr pattern matching, inline `//~ ERROR` annotations that bind source locations to diagnostics, and shared Miri test utilities imported by path.

## Risks
Alignment checks depend on layout, target pointer width, and whether an operation creates a reference or only a raw pointer. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `ERROR: alignment must be a power of 2`. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
