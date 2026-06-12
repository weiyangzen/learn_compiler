# Research: sources/sparse/validation/linear/logical.c

## Purpose
`sources/sparse/validation/linear/logical.c` is a Sparse validation fixture for logical operator control-flow and phi generation. The harness names the scenario `logical`. It primarily validates the linearizer: parsing produces a typed symbol tree, then Sparse emits linear IR with expected instructions and basic blocks.

## Important APIs/Data Structures
- Types/data structures: `struct S`.
- Functions or callable symbols: `os`, `ou`, `ol`, `od`, `as`, `au`, `al`, `ad`.
- Objects/globals touched by the test: `l`, `d`.

## Control Flow
The exercised flow includes labels/gotos (labels: 1, `goto`: 0); explicit returns (24). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize -m64 -fdump-ir -Wno-decl $file` for this file or for the named input set. The reportable integration point is Sparse linearization output, usually checked with `test-linearize` or equivalent `sparse -vir` options. The embedded expected output acts as a golden file, so instruction spelling and ordering matter.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.
- Data-model flags affect type sizes and pointer arithmetic, so the result can drift when target defaults or option parsing change.

## Test/Build Signals
- `check-name`: logical
- `check-command`: test-linearize -m64 -fdump-ir -Wno-decl $file
- `check-assert`: sizeof(void *) == 8 && sizeof(long) == 8 && sizeof(double) == 8
- Expected output/IR block has 194 non-empty line(s); representative text: `os:`.
