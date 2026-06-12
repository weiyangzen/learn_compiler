# Research: sources/sparse/validation/mem2reg/undef01.c

## Purpose
`sources/sparse/validation/mem2reg/undef01.c` is a Sparse validation fixture for promotion of memory temporaries to SSA registers. The harness names the scenario `undef01`. It primarily validates the mem2reg pass: addressable temporaries, loads, stores, aliases, and phi sources should be promoted or preserved as directed by the expected IR.

## Important APIs/Data Structures
- Functions or callable symbols: `foo`.
- Objects/globals touched by the test: `b`.

## Control Flow
The exercised flow includes loops (`for`: 1, `while`: 0, `do`: 0). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `sparse -Wmaybe-uninitialized $file` for this file or for the named input set. The reportable integration point is the SSA promotion pipeline and the optimizer passes that consume promoted values.

## Risks
- Diagnostic wording and source locations are part of the contract; parser or type-checker changes can break this test even when the core behavior is still correct.
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.

## Test/Build Signals
- `check-name`: undef01
- `check-command`: sparse -Wmaybe-uninitialized $file
- Expected diagnostics block has 1 non-empty line(s); representative text: `crazy04.c:3:13: warning: variable 'b' may be uninitialized`.
