# Research: sources/sparse/validation/pragma-once.c

## Purpose
`sources/sparse/validation/pragma-once.c` is a Sparse validation fixture for pragma preprocessor handling. The harness names the scenario `#pragma once`. It feeds a focused C fragment to Sparse so parser, type checker, or linearization behavior can be compared with the embedded expectation.

## Important APIs/Data Structures
- The file exposes a compact parser/preprocessor fixture rather than reusable APIs; its important surface is the exact token sequence fed to Sparse.

## Control Flow
The file is declaration-, initializer-, or preprocessor-oriented, so executable control flow is minimal; the harness observes parser, type, preprocessing, or IR output instead of runtime paths.

## Dependencies
includes `"pragma-once.c"`.

## Integration Points
The validation harness can use the default Sparse invocation or include this file from another validation case. The reportable integration point is the front-end parser/type-checker diagnostics and, where requested, emitted linear IR. Included helper files must remain compatible because the expected output is a property of the combined translation unit.

## Risks
- Macro expansion, include level, and predefined macro state are easy to perturb through seemingly unrelated preprocessor updates.

## Test/Build Signals
- `check-name`: #pragma once
