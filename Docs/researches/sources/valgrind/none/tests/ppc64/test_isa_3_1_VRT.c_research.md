# Research: sources/valgrind/none/tests/ppc64/test_isa_3_1_VRT.c

## Purpose
Exercises ISA 3.1 instructions whose primary visible result is a vector register target (`VRT`) or a related VSR/quad-precision value. Coverage includes vector compares, string isolate tests, decimal floating-point conversions, vector divide/modulo/multiply, mask expand/insert/extract families, quadword shifts/rotates, and quad-precision scalar compare/convert/min/max instructions.

## Important APIs/Data Structures
- `test_*` wrappers use inline assembly for each mnemonic and operand family.
- `testgroup_generic` maps wrappers to forms like `VRT,VRA,VRB`, `VRT,VRB`, `VRT,RA,RB`, `VRT,RB,UIM`, `FRTp,VRB`, and `VRT,FRBp`.
- Mask values in the table are used for special output rendering when an instruction returns SP, DP, estimated, bfloat16, or decimal/quad-like data.
- The file provides `current_cr`, `current_fpscr`, and `current_test` for shared CR/FPSCR and output handling.

## Control Flow
The executable follows the standard ISA 3.1 harness flow: parse options, build input tables, then iterate `testgroup_generic`. For each entry, `testfunction_generic` identifies operands from the form string, sets loop bounds, initializes vector/source/target registers and buffers, prints the input header, executes the wrapper unless `setup_only` is active, and prints VRT, CR/FPSCR, accumulator, or buffer results selected by the parsed form.

## Dependencies
- Gated by `HAS_ISA_3_1` with a `NO ISA 3.1 SUPPORT` fallback.
- Depends on `isa_3_1_helpers.h`, `isa_3_1_register_defines.h`, and the shared `test_isa_3_1_common.c` logic for vector register definitions, DFP/quad formatting, div/mod input selection, and output masks.
- Requires PPC64 AltiVec/VSX support, ISA 3.1 assembly mnemonics, and compiler acceptance of vector constraints.
- Uses signal handling and `setjmp` for optional recovery from unsupported instruction execution.

## Integration Points
- This file is the high-volume vector counterpart to `test_isa_3_1_RT.c` and shares the same form-driven setup/printing contract.
- Dotted compare/string instructions integrate with CR capture and `uses_RC` handling in the common code.
- Decimal and quad floating-point entries rely on common special printers to keep expected output deterministic across raw encodings, NaNs, infinities, and estimates.

## Risks
- Division and modulo instructions require careful source table selection to avoid unstable divide-by-zero or architecture-specific undefined results.
- Special output masks must match instruction semantics; wrong masks can hide or create apparent decode failures.
- Many instructions have undefined or partially defined lanes, so expected-output stability depends on the common suppression/undefined-printing policy.
- Compiler or assembler support for newer ISA 3.1 mnemonics is a hard prerequisite even before Valgrind behavior is tested.

## Test/Build Signals
- Supported runs end with `All done. Tested ... different instruction groups` after printing many vector result lines.
- Unsupported builds print `NO ISA 3.1 SUPPORT`.
- Regression status is determined by the associated `.vgtest`, `.stdout.exp`, and `.stderr.exp` outputs.
