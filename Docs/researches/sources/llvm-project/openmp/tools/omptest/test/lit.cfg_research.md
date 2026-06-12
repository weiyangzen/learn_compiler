# Research: sources/llvm-project/openmp/tools/omptest/test/lit.cfg

## Purpose
Configures lit to discover and run the ompTest unit-test executable as a GoogleTest suite.

## Important APIs/Data Structures
Sets `config.name`, `config.suffixes`, `config.test_source_root`, `config.test_exec_root`, and `config.test_format = lit.formats.GoogleTest(".", "unittests")`.

## Control Flow
At lit load time, imports `os` and `lit.formats`, defines dummy config names for pylint-only runs, then configures roots to the object directory and selects GoogleTest discovery for binaries matching the `unittests` pattern.

## Dependencies
Depends on Python lit, `lit.formats.GoogleTest`, and `config.test_obj_root` supplied by generated site configuration.

## Integration Points
Consumes the `omptest-unittests` binary emitted by CMake into the test object root. It is included in OpenMP's lit-driven test execution.

## Risks
`config.suffixes = ['']` is broad and relies on GoogleTest format filtering to find the intended binary. Misconfigured `test_obj_root` prevents discovery because both source and execution roots point there.

## Test/Build Signals
Lit should report an `OMPT ompTest` suite and enumerate GoogleTest cases from the `omptest-unittests` executable.
