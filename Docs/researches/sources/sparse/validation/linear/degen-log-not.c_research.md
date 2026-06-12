# Research: sources/sparse/validation/linear/degen-log-not.c

## Purpose
`sources/sparse/validation/linear/degen-log-not.c` is a Sparse validation fixture for array/function decay and degenerate expression lowering. The harness names the scenario `degenerate logical-not`. It primarily validates the linearizer: parsing produces a typed symbol tree, then Sparse emits linear IR with expected instructions and basic blocks.

## Important APIs/Data Structures
- Functions or callable symbols: `test_arr_addr`, `test_arr_addr0`, `test_arr_degen`, `fun`, `test_fun_addr`, `test_fun_degen`.
- Objects/globals touched by the test: `arr`.

## Control Flow
The exercised flow includes conditional branches (`if`: 5); explicit returns (10). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize -Wno-decl $file` for this file or for the named input set. The reportable integration point is Sparse linearization output, usually checked with `test-linearize` or equivalent `sparse -vir` options.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.

## Test/Build Signals
- `check-name`: degenerate logical-not
- `check-command`: test-linearize -Wno-decl $file
- Additional harness directives: `check-output-excludes`.
