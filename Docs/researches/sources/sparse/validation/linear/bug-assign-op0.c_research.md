# Research: sources/sparse/validation/linear/bug-assign-op0.c

## Purpose
`sources/sparse/validation/linear/bug-assign-op0.c` is a Sparse validation fixture for bug assign op0 validation behavior. The harness names the scenario `bug-assign-op0`. It primarily validates the linearizer: parsing produces a typed symbol tree, then Sparse emits linear IR with expected instructions and basic blocks.

## Important APIs/Data Structures
- Functions or callable symbols: `asr`, `lsr`, `divr`, `use`, `sdivul`, `udivsl`, `uldivs`, `sldivu`.
- Objects/globals touched by the test: `t`.

## Control Flow
The exercised flow includes explicit returns (7). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize -Wno-decl $file` for this file or for the named input set. The reportable integration point is Sparse linearization output, usually checked with `test-linearize` or equivalent `sparse -vir` options. The embedded expected output acts as a golden file, so instruction spelling and ordering matter.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.

## Test/Build Signals
- `check-name`: bug-assign-op0
- `check-command`: test-linearize -Wno-decl $file
- Expected output/IR block has 48 non-empty line(s); representative text: `asr:`.
