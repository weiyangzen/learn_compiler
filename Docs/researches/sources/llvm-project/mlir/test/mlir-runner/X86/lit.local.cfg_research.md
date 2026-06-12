# Research: sources/llvm-project/mlir/test/mlir-runner/X86/lit.local.cfg

## Purpose
Gates X86-specific `mlir-runner` tests on the corresponding build flag.

## Important APIs/Data Structures
Reads `config.mlir_run_x86_tests` and sets `config.unsupported`.

## Control Flow
If X86 runner tests are not enabled by the build, the subtree is marked unsupported.

## Dependencies
Depends on CMake-provided lit config variable `mlir_run_x86_tests`.

## Integration Points
Prevents architecture-specific runner tests from executing on unsupported builds.

## Risks
Incorrect build flag propagation can skip valid tests or attempt impossible execution.

## Test/Build Signals
Lit reports this directory unsupported unless X86 tests are enabled.

Source length: 5 lines.
