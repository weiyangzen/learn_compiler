# Research: sources/rust/src/tools/miri/tests/fail/unaligned_pointers/field_requires_parent_struct_alignment2.rs

## Purpose
This failing test exercises Miri alignment checks for references, raw pointers, atomics, packed fields, dynamic alignment, and promised alignment metadata. Source comments describe: / This tests that when a field sits at a well-aligned offset, accessing the field; / requires high alignment even if the field type has lower alignment requirements.. The expected diagnostic centers on based on pointer with alignment 1, but alignment 16 is required. Key exercised mechanisms include unsafe, ptr, offset, repr, align, and packed.

## Important APIs/data structures
Declared items: `fn foo(x: *const Aligned) -> u8`, `fn main()`, `type Aligned`, and `type Packed`. Important exercised APIs/constructs: `unsafe`, `ptr`, `offset`, `repr`, `align`, and `packed`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `repr`, `align`, `derive`, `foo`, `Aligned::default`, `std::ptr::addr_of`, `add`, and `cast`. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: none beyond the Rust prelude and items declared in the file. Crate/item attributes include `repr(C, align(16))`, `derive(Default, Copy, Clone)`, and `repr(C, packed)`. Semantic dependencies include `unsafe`, `ptr`, `offset`, `repr`, `align`, and `packed`.

## Integration points
Miri compiletest fail harness and stderr pattern matching, and inline `//~ ERROR` annotations that bind source locations to diagnostics.

## Risks
Alignment checks depend on layout, target pointer width, and whether an operation creates a reference or only a raw pointer. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `ERROR: based on pointer with alignment 1, but alignment 16 is required`. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
