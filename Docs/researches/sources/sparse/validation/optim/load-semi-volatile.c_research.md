# Research: sources/sparse/validation/optim/load-semi-volatile.c

## Purpose
`sources/sparse/validation/optim/load-semi-volatile.c` is a Sparse validation fixture for linear optimizer simplification and canonicalization. The harness names the scenario `load-semi-volatile`. It primarily validates optimizer rewrites on Sparse linear IR, including canonicalization, CSE, simplification, and dead-code cleanup.

## Important APIs/Data Structures
- Types/data structures: `struct s`.
- Functions or callable symbols: `foo`.
- Objects/globals touched by the test: `a`, `s`.

## Control Flow
The file is declaration-, initializer-, or preprocessor-oriented, so executable control flow is minimal; the harness observes parser, type, preprocessing, or IR output instead of runtime paths.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize -Wno-decl $file` for this file or for the named input set. The reportable integration point is optimized linear IR after Sparse simplification passes.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.
- Volatile accesses must not be optimized away or reordered in ways that invalidate the expected memory-operation sequence.

## Test/Build Signals
- `check-name`: load-semi-volatile
- `check-command`: test-linearize -Wno-decl $file
- Additional harness directives: `check-description`.
