# Research: sources/sparse/validation/linear/call-basic.c

## Purpose
`sources/sparse/validation/linear/call-basic.c` is a Sparse validation fixture for call instruction generation and function pointer lowering. The harness names the scenario `basic function calls`. It primarily validates the linearizer: parsing produces a typed symbol tree, then Sparse emits linear IR with expected instructions and basic blocks.

## Important APIs/Data Structures
- Functions or callable symbols: `fun`, `symbol`, `pointer0`, `pointer1`, `builtin`, `__builtin_popcount`.
- Builtins: `__builtin_popcount`.

## Control Flow
The file is declaration-, initializer-, or preprocessor-oriented, so executable control flow is minimal; the harness observes parser, type, preprocessing, or IR output instead of runtime paths.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize -Wno-decl $file` for this file or for the named input set. The reportable integration point is Sparse linearization output, usually checked with `test-linearize` or equivalent `sparse -vir` options. The embedded expected output acts as a golden file, so instruction spelling and ordering matter.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.

## Test/Build Signals
- `check-name`: basic function calls
- `check-command`: test-linearize -Wno-decl $file
- Expected output/IR block has 20 non-empty line(s); representative text: `symbol:`.
