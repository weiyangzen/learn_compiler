# Research: sources/sparse/validation/preprocessor/counter3.c

## Purpose
`sources/sparse/validation/preprocessor/counter3.c` is a Sparse validation fixture for preprocessor macro, include, and builtin behavior. The harness names the scenario `__COUNTER__ #3`. It primarily validates the preprocessor front end before normal semantic analysis, using macro expansion, include state, or command-line preprocessing modes.

## Important APIs/Data Structures
- The file exposes a compact parser/preprocessor fixture rather than reusable APIs; its important surface is the exact token sequence fed to Sparse.

## Control Flow
The file is declaration-, initializer-, or preprocessor-oriented, so executable control flow is minimal; the harness observes parser, type, preprocessing, or IR output instead of runtime paths.

## Dependencies
includes `"counter2.c"`; uses command-line preprocessing options in `sparse -Ipreprocessor -E preprocessor/counter1.c $file`.

## Integration Points
The validation harness invokes `sparse -Ipreprocessor -E preprocessor/counter1.c $file` for this file or for the named input set. The reportable integration point is preprocessing output, macro state, command-line define handling, or include bookkeeping. Included helper files must remain compatible because the expected output is a property of the combined translation unit. The embedded expected output acts as a golden file, so instruction spelling and ordering matter.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.
- Macro expansion, include level, and predefined macro state are easy to perturb through seemingly unrelated preprocessor updates.

## Test/Build Signals
- `check-name`: __COUNTER__ #3
- `check-command`: sparse -Ipreprocessor -E preprocessor/counter1.c $file
- Expected output/IR block has 5 non-empty line(s); representative text: `0`.
