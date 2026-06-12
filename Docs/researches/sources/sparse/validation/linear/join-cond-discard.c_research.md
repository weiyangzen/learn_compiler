# Research: sources/sparse/validation/linear/join-cond-discard.c

## Purpose
`sources/sparse/validation/linear/join-cond-discard.c` is a Sparse validation fixture for join cond discard validation behavior. The harness names the scenario `join-cond-discard`. It primarily validates the linearizer: parsing produces a typed symbol tree, then Sparse emits linear IR with expected instructions and basic blocks.

## Important APIs/Data Structures
- Functions or callable symbols: `abort`, `bar`, `qux`.
- Attributes under test: `noreturn`.

## Control Flow
The exercised flow includes explicit returns (2). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize -Wno-decl $file` for this file or for the named input set. The reportable integration point is Sparse linearization output, usually checked with `test-linearize` or equivalent `sparse -vir` options.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.
- GNU attribute grammar and attribute propagation must stay consistent across declarations, function pointers, and redeclarations.

## Test/Build Signals
- `check-name`: join-cond-discard
- `check-command`: test-linearize -Wno-decl $file
- Additional harness directives: `check-output-excludes`.
