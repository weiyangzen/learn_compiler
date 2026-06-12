# Research: sources/sparse/validation/flex-array-union-array-yes.c

## Purpose
`sources/sparse/validation/flex-array-union-array-yes.c` is a Sparse validation fixture for flexible array member layout and initialization rules. The harness names the scenario `flex-array-union-yes`. It feeds a focused C fragment to Sparse so parser, type checker, or linearization behavior can be compared with the embedded expectation.

## Important APIs/Data Structures
- The file exposes a compact parser/preprocessor fixture rather than reusable APIs; its important surface is the exact token sequence fed to Sparse.

## Control Flow
The file is declaration-, initializer-, or preprocessor-oriented, so executable control flow is minimal; the harness observes parser, type, preprocessing, or IR output instead of runtime paths.

## Dependencies
includes `"flex-array-union-array.h"`.

## Integration Points
The validation harness invokes `sparse -Wflexible-array-array -Wflexible-array-union $file` for this file or for the named input set. The reportable integration point is the front-end parser/type-checker diagnostics and, where requested, emitted linear IR. Included helper files must remain compatible because the expected output is a property of the combined translation unit.

## Risks
- Diagnostic wording and source locations are part of the contract; parser or type-checker changes can break this test even when the core behavior is still correct.
- Macro expansion, include level, and predefined macro state are easy to perturb through seemingly unrelated preprocessor updates.

## Test/Build Signals
- `check-name`: flex-array-union-yes
- `check-command`: sparse -Wflexible-array-array -Wflexible-array-union $file
- Expected diagnostics block has 2 non-empty line(s); representative text: `flex-array-union-array-yes.c: note: in included file:`.
