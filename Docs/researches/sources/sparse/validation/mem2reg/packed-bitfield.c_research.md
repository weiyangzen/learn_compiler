# Research: sources/sparse/validation/mem2reg/packed-bitfield.c

## Purpose
`sources/sparse/validation/mem2reg/packed-bitfield.c` is a Sparse validation fixture for bit-field layout, signedness, and access lowering. The harness names the scenario `packed-bitfield`. It primarily validates the mem2reg pass: addressable temporaries, loads, stores, aliases, and phi sources should be promoted or preserved as directed by the expected IR.

## Important APIs/Data Structures
- Types/data structures: `struct s`.
- Functions or callable symbols: `foo`.
- Attributes under test: `__packed__`.

## Control Flow
The exercised flow includes loops (`for`: 0, `while`: 1, `do`: 0); labels/gotos (labels: 1, `goto`: 0). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize -fmem2reg $file` for this file or for the named input set. The reportable integration point is the SSA promotion pipeline and the optimizer passes that consume promoted values. The embedded expected output acts as a golden file, so instruction spelling and ordering matter.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.
- GNU attribute grammar and attribute propagation must stay consistent across declarations, function pointers, and redeclarations.

## Test/Build Signals
- `check-name`: packed-bitfield
- `check-command`: test-linearize -fmem2reg $file
- Additional harness directives: `check-output-contains`.
- Expected output/IR block has 10 non-empty line(s); representative text: `foo:`.
