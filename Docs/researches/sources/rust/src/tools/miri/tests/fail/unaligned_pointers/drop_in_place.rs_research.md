# Research: sources/rust/src/tools/miri/tests/fail/unaligned_pointers/drop_in_place.rs

## Purpose
This failing test exercises Miri alignment checks for references, raw pointers, atomics, packed fields, dynamic alignment, and promised alignment metadata. Source comments describe: Create an unaligned pointer. The file is a failing regression case named `drop-in-place`, so its observable signal is whether Miri accepts or rejects that scenario under the harness. Key exercised mechanisms include unsafe, ptr, repr, and align.

## Important APIs/data structures
Declared items: `fn drop(&mut self)`, `fn main()`, `type HasDrop`, and `type PartialDrop`. Important exercised APIs/constructs: `unsafe`, `ptr`, `repr`, and `align`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `repr`, `drop`, `align`, `core::ptr::addr_of_mut`, `add`, and `core::ptr::drop_in_place`. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture.

## Dependencies
Imports/modules: none beyond the Rust prelude and items declared in the file. Crate/item attributes include `repr(transparent)`, and `repr(C, align(2))`. Semantic dependencies include `unsafe`, `ptr`, `repr`, and `align`.

## Integration points
Miri compiletest fail harness and stderr pattern matching.

## Risks
Alignment checks depend on layout, target pointer width, and whether an operation creates a reference or only a raw pointer. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
