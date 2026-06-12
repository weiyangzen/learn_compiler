# Research: sources/sparse/validation/linear/bitfield-store.c

## Purpose
`sources/sparse/validation/linear/bitfield-store.c` is a Sparse validation fixture for bit-field layout, signedness, and access lowering. The harness names the scenario `bitfield-store`. It primarily validates the linearizer: parsing produces a typed symbol tree, then Sparse emits linear IR with expected instructions and basic blocks.

## Important APIs/Data Structures
- Functions or callable symbols: `foo`.

## Control Flow
The exercised flow includes explicit returns (1). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize -Wno-decl $file` for this file or for the named input set. The reportable integration point is Sparse linearization output, usually checked with `test-linearize` or equivalent `sparse -vir` options.

## Risks
- Diagnostic wording and source locations are part of the contract; parser or type-checker changes can break this test even when the core behavior is still correct.
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.

## Test/Build Signals
- `check-name`: bitfield-store
- `check-command`: test-linearize -Wno-decl $file
- Additional harness directives: `check-output-contains`.
- Expected diagnostics block has 1 non-empty line(s); representative text: `linear/bitfield-store.c:9:22: warning: cast truncates bits from constant value (56781234 becomes 1234)`.
