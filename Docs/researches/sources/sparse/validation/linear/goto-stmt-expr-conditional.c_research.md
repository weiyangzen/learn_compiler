# Research: sources/sparse/validation/linear/goto-stmt-expr-conditional.c

## Purpose
`sources/sparse/validation/linear/goto-stmt-expr-conditional.c` is a Sparse validation fixture for goto, label, and reserved-label parsing rules. The harness names the scenario `goto-stmt-expr-conditional`. It primarily validates the linearizer: parsing produces a typed symbol tree, then Sparse emits linear IR with expected instructions and basic blocks.

## Important APIs/Data Structures
- Functions or callable symbols: `t`, `f`.

## Control Flow
The exercised flow includes labels/gotos (labels: 2, `goto`: 3); explicit returns (2). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize -Wno-decl $file` for this file or for the named input set. The reportable integration point is Sparse linearization output, usually checked with `test-linearize` or equivalent `sparse -vir` options.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.

## Test/Build Signals
- `check-name`: goto-stmt-expr-conditional
- `check-command`: test-linearize -Wno-decl $file
- Additional harness directives: `check-output-excludes`.
