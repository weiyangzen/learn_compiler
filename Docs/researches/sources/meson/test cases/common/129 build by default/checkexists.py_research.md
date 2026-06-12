# Research: sources/meson/test cases/common/129 build by default/checkexists.py

## Purpose
Python helper script for fixture directory `sources/meson/test cases/common/129 build by default`.

Source size: 196 bytes. Parent fixture/directory: `sources/meson/test cases/common/129 build by default`.

## Important APIs/Data Structures
- Imports: `os.path`, `sys`.

## Control Flow
- Reads command-line arguments supplied by Meson custom targets/tests.

## Dependencies
- Python modules: `os.path`, `sys`.

## Integration Points
- Invoked from Meson/CMake build definitions in `sources/meson/test cases/common/129 build by default` as a generator, checker, or test helper.

## Risks
- Path, argv, and working-directory assumptions are part of the fixture contract.
- Generated output content/order must remain deterministic for backend comparisons.

## Test/Build Signals
- Successful script exit and expected generated/checker outputs are observed by the parent project test.
