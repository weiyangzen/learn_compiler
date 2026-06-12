# Research: sources/sparse/validation/linear/asm-out0.c

## Purpose
`sources/sparse/validation/linear/asm-out0.c` is a Sparse validation fixture for inline assembly parsing and linearization. The harness names the scenario `asm-out0`. It primarily validates the linearizer: parsing produces a typed symbol tree, then Sparse emits linear IR with expected instructions and basic blocks.

## Important APIs/Data Structures
- Functions or callable symbols: `asm_out0`, `volatile`.
- Objects/globals touched by the test: `mem`.

## Control Flow
The file is declaration-, initializer-, or preprocessor-oriented, so executable control flow is minimal; the harness observes parser, type, preprocessing, or IR output instead of runtime paths.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize -m64 -fdump-ir $file` for this file or for the named input set. The reportable integration point is Sparse linearization output, usually checked with `test-linearize` or equivalent `sparse -vir` options. The embedded expected output acts as a golden file, so instruction spelling and ordering matter.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.
- Data-model flags affect type sizes and pointer arithmetic, so the result can drift when target defaults or option parsing change.
- Volatile accesses must not be optimized away or reordered in ways that invalidate the expected memory-operation sequence.

## Test/Build Signals
- `check-name`: asm-out0
- `check-command`: test-linearize -m64 -fdump-ir $file
- Expected output/IR block has 9 non-empty line(s); representative text: `asm_out0:`.
