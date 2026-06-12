# Research: sources/sparse/validation/linear/asm-toplevel.c

## Purpose
`sources/sparse/validation/linear/asm-toplevel.c` is a Sparse validation fixture for inline assembly parsing and linearization. The harness names the scenario `asm-toplevel.c`. It primarily validates the linearizer: parsing produces a typed symbol tree, then Sparse emits linear IR with expected instructions and basic blocks.

## Important APIs/Data Structures
- Functions or callable symbols: `__asm__`.

## Control Flow
The file is declaration-, initializer-, or preprocessor-oriented, so executable control flow is minimal; the harness observes parser, type, preprocessing, or IR output instead of runtime paths.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize $file` for this file or for the named input set. The reportable integration point is Sparse linearization output, usually checked with `test-linearize` or equivalent `sparse -vir` options.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.

## Test/Build Signals
- `check-name`: asm-toplevel.c
- `check-command`: test-linearize $file
- Additional harness directives: `check-output-contains`.
