# Research: sources/sparse/validation/linear/bitfield-size.c

## Purpose
`sources/sparse/validation/linear/bitfield-size.c` is a Sparse validation fixture for bit-field layout, signedness, and access lowering. The harness names the scenario `bitfield-size`. It primarily validates the linearizer: parsing produces a typed symbol tree, then Sparse emits linear IR with expected instructions and basic blocks.

## Important APIs/Data Structures
- Types/data structures: `struct u`, `struct s`.
- Functions or callable symbols: `upostinc`, `upreinc`, `ucpy`, `spostinc`, `spreinc`, `scpy`.

## Control Flow
The exercised flow includes explicit returns (12). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize -m64 -Wno-decl -fdump-ir  $file` for this file or for the named input set. The reportable integration point is Sparse linearization output, usually checked with `test-linearize` or equivalent `sparse -vir` options. The embedded expected output acts as a golden file, so instruction spelling and ordering matter.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.
- Data-model flags affect type sizes and pointer arithmetic, so the result can drift when target defaults or option parsing change.

## Test/Build Signals
- `check-name`: bitfield-size
- `check-command`: test-linearize -m64 -Wno-decl -fdump-ir  $file
- `check-assert`: sizeof(void *) == 8
- Expected output/IR block has 118 non-empty line(s); representative text: `upostinc:`.
