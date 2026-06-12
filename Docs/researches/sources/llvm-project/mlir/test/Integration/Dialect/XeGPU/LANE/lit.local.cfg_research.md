# Research: sources/llvm-project/mlir/test/Integration/Dialect/XeGPU/LANE/lit.local.cfg

## Purpose
This lit config gates XeGPU LANE integration tests on XeVM test enablement and Level Zero runner support.

## Important APIs/Data Structures
It reads `config.run_xevm_tests` and `config.enable_levelzero_runner`, setting `config.unsupported` if either is false.

## Control Flow
The file applies two independent checks; failing either marks the directory unsupported.

## Dependencies
It depends on lit site variables for XeVM testing and Level Zero runtime availability.

## Integration Points
It protects XeGPU LANE tests that require Intel GPU/Level Zero execution support.

## Risks
The file does not expose substitutions or partial support; all tests below share the same requirements.

## Test/Build Signals
The directory runs only with both XeVM tests and Level Zero runner enabled.
