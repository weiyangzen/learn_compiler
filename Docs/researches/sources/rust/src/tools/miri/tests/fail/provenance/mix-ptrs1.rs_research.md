# Research: sources/rust/src/tools/miri/tests/fail/provenance/mix-ptrs1.rs

## Purpose
This failing test exercises Miri pointer provenance tracking where integer copies, transmutes, mixed pointers, and exposed addresses must not silently create valid access permissions. Source comments describe: We want to do a scalar read of a pointer at offset PTR_SIZE/2 into this array. But we; cannot use a packed struct or `read_unaligned`, as those use the memcpy code path in. The expected diagnostic centers on no provenance. Key exercised mechanisms include unsafe, ptr, offset, read, write, and align.

## Important APIs/data structures
Declared items: `fn main()`, and `static/const PTR_SIZE`. Important exercised APIs/constructs: `unsafe`, `ptr`, `offset`, `read`, `write`, `align`, and `packed`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `as_mut_ptr`, `add`, `write_unaligned`, `assert_eq`, `with_addr`, and `addr`. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: `use std::{mem, ptr}`. Semantic dependencies include `unsafe`, `ptr`, `offset`, `read`, `write`, `align`, and `packed`.

## Integration points
Miri compiletest fail harness and stderr pattern matching, and inline `//~ ERROR` annotations that bind source locations to diagnostics.

## Risks
Provenance diagnostics are model-sensitive; strict/exposed provenance policy changes can alter whether the same pointer manipulation fails early or late. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `ERROR: no provenance`. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
