# Research: sources/sparse/validation/parsing/attr-cleanup.c

## Purpose
`sources/sparse/validation/parsing/attr-cleanup.c` is a Sparse validation fixture for parser coverage for GNU/C attributes. The harness names the scenario `attr-cleanup`. It primarily validates parser acceptance and recovery for declaration grammar extensions.

## Important APIs/Data Structures
- Macros: `__cleanup`.
- Functions or callable symbols: `fun`, `test`.
- Attributes under test: `__cleanup__(F`, `cleanup`, `cleanup(`, `cleanup(fun`, `cleanup(fun, fun`.

## Control Flow
The exercised flow includes loops (`for`: 3, `while`: 0, `do`: 0); explicit returns (1). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `sparse -Wunknown-attribute $file` for this file or for the named input set. The reportable integration point is the front-end parser/type-checker diagnostics and, where requested, emitted linear IR.

## Risks
- Diagnostic wording and source locations are part of the contract; parser or type-checker changes can break this test even when the core behavior is still correct.
- Macro expansion, include level, and predefined macro state are easy to perturb through seemingly unrelated preprocessor updates.
- GNU attribute grammar and attribute propagation must stay consistent across declarations, function pointers, and redeclarations.

## Test/Build Signals
- `check-name`: attr-cleanup
- `check-command`: sparse -Wunknown-attribute $file
- Expected diagnostics block has 5 non-empty line(s); representative text: `parsing/attr-cleanup.c:10:17: error: argument is not an identifier`.
