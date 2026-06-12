# Research: sources/meson/test cases/common/135 custom target object output/obj_generator.py

## Purpose
Python helper script for fixture directory `sources/meson/test cases/common/135 custom target object output`.

Source size: 523 bytes. Parent fixture/directory: `sources/meson/test cases/common/135 custom target object output`.

## Important APIs/Data Structures
- Imports: `subprocess`, `sys`.

## Control Flow
- Executed as a script through its __main__ guard.
- Reads command-line arguments supplied by Meson custom targets/tests.

## Dependencies
- Python modules: `subprocess`, `sys`.

## Integration Points
- Invoked from Meson/CMake build definitions in `sources/meson/test cases/common/135 custom target object output` as a generator, checker, or test helper.

## Risks
- Path, argv, and working-directory assumptions are part of the fixture contract.
- Generated output content/order must remain deterministic for backend comparisons.

## Test/Build Signals
- Successful script exit and expected generated/checker outputs are observed by the parent project test.
