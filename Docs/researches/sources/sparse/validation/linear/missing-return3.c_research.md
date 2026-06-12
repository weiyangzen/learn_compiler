# Research: sources/sparse/validation/linear/missing-return3.c

## Purpose
`sources/sparse/validation/linear/missing-return3.c` is a Sparse validation fixture for missing return diagnostics and CFG termination. The harness names the scenario `missing-return3`. It primarily validates the linearizer: parsing produces a typed symbol tree, then Sparse emits linear IR with expected instructions and basic blocks.

## Important APIs/Data Structures
- Functions or callable symbols: `foo`, `ref`.

## Control Flow
The exercised flow includes conditional branches (`if`: 1); explicit returns (3). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `sparse -vir -flinearize=last $file` for this file or for the named input set. The reportable integration point is Sparse linearization output, usually checked with `test-linearize` or equivalent `sparse -vir` options.

## Risks
- Diagnostic wording and source locations are part of the contract; parser or type-checker changes can break this test even when the core behavior is still correct.
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.

## Test/Build Signals
- `check-name`: missing-return3
- `check-command`: sparse -vir -flinearize=last $file
- Expected diagnostics block has 1 non-empty line(s); representative text: `linear/missing-return3.c:4:17: error: return with no return value`.
