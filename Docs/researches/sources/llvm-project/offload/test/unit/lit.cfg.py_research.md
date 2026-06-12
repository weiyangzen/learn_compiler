# Research: sources/llvm-project/offload/test/unit/lit.cfg.py

## Purpose
Lit configuration for the Offload unit-test suite.

## Important APIs/data structures
Uses `lit.formats.GoogleTest`, `config.unittest_dir`, `config.llvm_build_mode`, and an empty suffix list so discovery is driven by GoogleTest binaries ending in `.unittests`.

## Control flow
Sets suite name, execution root, source root, and test format. Lit then runs compiled unit-test executables from the build tree rather than source files.

## Dependencies
Depends on LLVM lit substitutions, Clang offload compilation, libomptarget/liboffload runtime support, and FileCheck.

## Integration points
Integrated by LLVM lit when discovering and running offload GoogleTest unit binaries.

## Risks
If `config.unittest_dir` or build-mode naming changes, lit will fail to discover tests. Empty suffixes are intentional and should not be changed to source suffixes.

## Test/build signals
A valid LLVM/offload build should expose `.unittests` GoogleTest binaries under this suite.

## Source notes
This report covers only `sources/llvm-project/offload/test/unit/lit.cfg.py` (22 source lines) from work item `group_006395`.
