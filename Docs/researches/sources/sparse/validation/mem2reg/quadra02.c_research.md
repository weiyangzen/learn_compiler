# Research: sources/sparse/validation/mem2reg/quadra02.c

## Purpose
`sources/sparse/validation/mem2reg/quadra02.c` is a Sparse validation fixture for promotion of memory temporaries to SSA registers. The harness names the scenario `quadratic vars`. It primarily validates the mem2reg pass: addressable temporaries, loads, stores, aliases, and phi sources should be promoted or preserved as directed by the expected IR.

## Important APIs/Data Structures
- Macros: `PAT`.
- Functions or callable symbols: `foo`.

## Control Flow
The file is declaration-, initializer-, or preprocessor-oriented, so executable control flow is minimal; the harness observes parser, type, preprocessing, or IR output instead of runtime paths.

## Dependencies
includes `"repeat.h"`; uses command-line preprocessing options in `test-linearize -I. $file`.

## Integration Points
The validation harness invokes `test-linearize -I. $file` for this file or for the named input set. The reportable integration point is the SSA promotion pipeline and the optimizer passes that consume promoted values. Included helper files must remain compatible because the expected output is a property of the combined translation unit.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.
- Macro expansion, include level, and predefined macro state are easy to perturb through seemingly unrelated preprocessor updates.

## Test/Build Signals
- `check-name`: quadratic vars
- `check-command`: test-linearize -I. $file
- Additional harness directives: `check-output-excludes`, `check-timeout`.
