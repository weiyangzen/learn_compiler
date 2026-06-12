# Research: sources/llvm-project/openmp/runtime/test/Unit/lit.cfg.py

## Purpose
This lit configuration defines the OpenMP runtime unit-test suite that uses GoogleTest executables rather than source-file lit tests.

## Important APIs/data structures
The file sets `config.name`, `config.suffixes`, `config.test_exec_root`, `config.test_source_root`, and `config.test_format`. It uses `lit.formats.GoogleTest(config.llvm_build_mode, "Tests")` to discover tests in a built GoogleTest binary named `Tests`.

## Control flow
Lit imports Python modules, names the suite `OpenMP-Unit`, disables source suffix discovery with an empty suffix list, points both source and execution roots at `config.openmp_unittests_dir`, and installs the GoogleTest format.

## Dependencies
It depends on lit's Python API, a configured `openmp_unittests_dir`, a valid `llvm_build_mode`, and a built GoogleTest executable layout understood by `lit.formats.GoogleTest`.

## Integration points
This configuration is separate from the runtime C lit tests but participates in the broader OpenMP test infrastructure. It is selected when running OpenMP unit tests and not directly by the affinity source tests.

## Risks
If `openmp_unittests_dir` or `llvm_build_mode` is missing from the generated site config, lit discovery will fail. Empty suffixes are intentional; adding suffixes would change test discovery semantics.

## Test/build signals
The signal is lit successfully listing and running GoogleTest cases under the `OpenMP-Unit` suite. Build failures would appear before this file is used if the `Tests` binary is missing.
