# Research: sources/sparse/validation/mem2reg/volatile-store00.c

## Purpose
`sources/sparse/validation/mem2reg/volatile-store00.c` is a Sparse validation fixture for promotion of memory temporaries to SSA registers. The harness names the scenario `keep volatile stores`. It primarily validates the mem2reg pass: addressable temporaries, loads, stores, aliases, and phi sources should be promoted or preserved as directed by the expected IR.

## Important APIs/Data Structures
- Functions or callable symbols: `foo`, `bar`, `baz`.
- Objects/globals touched by the test: `i`.

## Control Flow
The file is declaration-, initializer-, or preprocessor-oriented, so executable control flow is minimal; the harness observes parser, type, preprocessing, or IR output instead of runtime paths.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize -Wno-decl -fdump-ir=mem2reg $file` for this file or for the named input set. The reportable integration point is the SSA promotion pipeline and the optimizer passes that consume promoted values.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.
- Volatile accesses must not be optimized away or reordered in ways that invalidate the expected memory-operation sequence.

## Test/Build Signals
- `check-name`: keep volatile stores
- `check-command`: test-linearize -Wno-decl -fdump-ir=mem2reg $file
