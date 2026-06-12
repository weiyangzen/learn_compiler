# Research: sources/sparse/validation/linear/unexamined-base-type.c

## Purpose
`sources/sparse/validation/linear/unexamined-base-type.c` is a Sparse validation fixture for unexamined base type validation behavior. The harness names the scenario `unexamined base type`. It primarily validates the linearizer: parsing produces a typed symbol tree, then Sparse emits linear IR with expected instructions and basic blocks.

## Important APIs/Data Structures
- Macros: `__force`.
- Types/data structures: `struct s`.
- Functions or callable symbols: `foo`, `bar`.
- Objects/globals touched by the test: `a`.
- Attributes under test: `force`.

## Control Flow
The exercised flow includes loops (`for`: 2, `while`: 0, `do`: 0); switch dispatch (`switch`: 0, `case`: 2); explicit returns (1). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize -Wno-decl $file` for this file or for the named input set. The reportable integration point is Sparse linearization output, usually checked with `test-linearize` or equivalent `sparse -vir` options.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.
- GNU attribute grammar and attribute propagation must stay consistent across declarations, function pointers, and redeclarations.

## Test/Build Signals
- `check-name`: unexamined base type
- `check-command`: test-linearize -Wno-decl $file
- Additional harness directives: `check-description`, `check-output-excludes`.
