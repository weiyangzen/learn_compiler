# Research: sources/sparse/validation/linear/label-scope-cgoto.c

## Purpose
`sources/sparse/validation/linear/label-scope-cgoto.c` is a Sparse validation fixture for label scoping, attributes, and statement-expression integration. The harness names the scenario `linear/label-scope-cgoto`. It primarily validates the linearizer: parsing produces a typed symbol tree, then Sparse emits linear IR with expected instructions and basic blocks.

## Important APIs/Data Structures
- The file exposes a compact parser/preprocessor fixture rather than reusable APIs; its important surface is the exact token sequence fed to Sparse.

## Control Flow
The file is declaration-, initializer-, or preprocessor-oriented, so executable control flow is minimal; the harness observes parser, type, preprocessing, or IR output instead of runtime paths.

## Dependencies
includes `<label-scope-cgoto.c>`; uses command-line preprocessing options in `test-linearize -Wno-decl -I. $file`.

## Integration Points
The validation harness invokes `test-linearize -Wno-decl -I. $file` for this file or for the named input set. The reportable integration point is Sparse linearization output, usually checked with `test-linearize` or equivalent `sparse -vir` options. Included helper files must remain compatible because the expected output is a property of the combined translation unit.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.
- Macro expansion, include level, and predefined macro state are easy to perturb through seemingly unrelated preprocessor updates.

## Test/Build Signals
- `check-name`: linear/label-scope-cgoto
- `check-command`: test-linearize -Wno-decl -I. $file
- Additional harness directives: `check-output-excludes`.
