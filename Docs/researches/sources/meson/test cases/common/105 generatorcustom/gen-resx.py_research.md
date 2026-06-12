# Research: sources/meson/test cases/common/105 generatorcustom/gen-resx.py

## Purpose
Python helper script for fixture directory `sources/meson/test cases/common/105 generatorcustom`.

Source size: 148 bytes. Parent fixture/directory: `sources/meson/test cases/common/105 generatorcustom`.

## Important APIs/Data Structures
- Imports: `sys`.

## Control Flow
- Reads command-line arguments supplied by Meson custom targets/tests.
- Reads or writes fixture files as part of generated-source validation.

## Dependencies
- Python modules: `sys`.

## Integration Points
- Invoked from Meson/CMake build definitions in `sources/meson/test cases/common/105 generatorcustom` as a generator, checker, or test helper.

## Risks
- Path, argv, and working-directory assumptions are part of the fixture contract.
- Generated output content/order must remain deterministic for backend comparisons.

## Test/Build Signals
- Successful script exit and expected generated/checker outputs are observed by the parent project test.
