# Research: sources/sparse/validation/optim/cast-kinds.c

## Purpose
`sources/sparse/validation/optim/cast-kinds.c` is a Sparse validation fixture for linear optimizer simplification and canonicalization. The harness names the scenario `cast-kinds`. It primarily validates optimizer rewrites on Sparse linear IR, including canonicalization, CSE, simplification, and dead-code cleanup.

## Important APIs/Data Structures
- Types/data structures: `uint`, `ulong`.
- Functions or callable symbols: `uint_2_int`, `long_2_int`, `ulong_2_int`, `vptr_2_int`, `iptr_2_int`, `float_2_int`, `double_2_int`, `int_2_uint`, `long_2_uint`, `ulong_2_uint`, `vptr_2_uint`, `iptr_2_uint`, `float_2_uint`, `double_2_uint`, `int_2_long`, `uint_2_long`, plus 34 more.

## Control Flow
The exercised flow includes explicit returns (50). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize -Wno-int-to-pointer-cast -Wno-pointer-to-int-cast -m64 $file` for this file or for the named input set. The reportable integration point is optimized linear IR after Sparse simplification passes. The embedded expected output acts as a golden file, so instruction spelling and ordering matter.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.
- Data-model flags affect type sizes and pointer arithmetic, so the result can drift when target defaults or option parsing change.

## Test/Build Signals
- `check-name`: cast-kinds
- `check-command`: test-linearize -Wno-int-to-pointer-cast -Wno-pointer-to-int-cast -m64 $file
- `check-assert`: sizeof(void *) == 8 && sizeof(long) == 8 && sizeof(double) == 8
- Expected output/IR block has 235 non-empty line(s); representative text: `uint_2_int:`.
