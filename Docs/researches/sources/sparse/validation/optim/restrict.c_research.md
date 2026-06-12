# Research: sources/sparse/validation/optim/restrict.c

## Purpose
`sources/sparse/validation/optim/restrict.c` is a Sparse validation fixture for linear optimizer simplification and canonicalization. The harness names the scenario `optim/restrict`. It primarily validates optimizer rewrites on Sparse linear IR, including canonicalization, CSE, simplification, and dead-code cleanup.

## Important APIs/Data Structures
- Functions or callable symbols: `f00u`, `f00r`, `f01u`, `f01r`.

## Control Flow
The file is declaration-, initializer-, or preprocessor-oriented, so executable control flow is minimal; the harness observes parser, type, preprocessing, or IR output instead of runtime paths.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize -Wno-decl $file` for this file or for the named input set. The reportable integration point is optimized linear IR after Sparse simplification passes. The embedded expected output acts as a golden file, so instruction spelling and ordering matter.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.

## Test/Build Signals
- `check-name`: optim/restrict
- `check-command`: test-linearize -Wno-decl $file
- Expected output/IR block has 30 non-empty line(s); representative text: `f00u:`.
