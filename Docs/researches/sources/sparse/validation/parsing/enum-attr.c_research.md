# Research: sources/sparse/validation/parsing/enum-attr.c

## Purpose
`sources/sparse/validation/parsing/enum-attr.c` is a Sparse validation fixture for parser coverage for GNU/C attributes. The harness names the scenario `enum-attr`. It primarily validates parser acceptance and recovery for declaration grammar extensions.

## Important APIs/Data Structures
- Macros: `__attr`.
- Types/data structures: `enum odd`, `enum bad`.
- Attributes under test: `deprecated`.

## Control Flow
The file is declaration-, initializer-, or preprocessor-oriented, so executable control flow is minimal; the harness observes parser, type, preprocessing, or IR output instead of runtime paths.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness can use the default Sparse invocation or include this file from another validation case. The reportable integration point is the front-end parser/type-checker diagnostics and, where requested, emitted linear IR.

## Risks
- Diagnostic wording and source locations are part of the contract; parser or type-checker changes can break this test even when the core behavior is still correct.
- Macro expansion, include level, and predefined macro state are easy to perturb through seemingly unrelated preprocessor updates.
- GNU attribute grammar and attribute propagation must stay consistent across declarations, function pointers, and redeclarations.

## Test/Build Signals
- `check-name`: enum-attr
- Expected diagnostics block has 7 non-empty line(s); representative text: `parsing/enum-attr.c:10:15: error: typename in expression`.
