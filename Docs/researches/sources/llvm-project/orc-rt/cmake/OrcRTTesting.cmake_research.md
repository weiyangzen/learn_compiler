# Research: sources/llvm-project/orc-rt/cmake/OrcRTTesting.cmake

## Purpose
Discovers LLVM testing tools needed by ORC-RT tests and records whether they are available.

## Important APIs/Data Structures
Uses `ORC_RT_LLVM_TOOLS_AVAILABLE`, `ORC_RT_LLVM_TOOLS_DIR`, `ORC_RT_TEST_DEPS`, `ORC_RT_FILECHECK_EXECUTABLE`, and `ORC_RT_NOT_EXECUTABLE`.

## Control Flow
Derives a tools directory from `LLVM_BINARY_DIR` when present, adds CMake target dependencies for `llvm-lit`, `FileCheck`, and `not` if targets exist, then searches for `FileCheck` and `not`; missing tools set availability false and emit status messages.

## Dependencies
Depends on CMake `find_program`, optional LLVM build targets, and standard LLVM test utilities.

## Integration Points
Included by ORC-RT test configuration to decide whether lit tests can be enabled and which build targets they depend on.

## Risks
The script only checks `FileCheck` and `not`; other lit-time dependencies may still be missing. `ORC_RT_LLVM_TOOLS_DIR` is derived only when LLVM binary dir is defined.

## Test/Build Signals
Configuration messages about missing `FileCheck` or `not` are the primary signal. `ORC_RT_LLVM_TOOLS_AVAILABLE` controls downstream test enablement.
