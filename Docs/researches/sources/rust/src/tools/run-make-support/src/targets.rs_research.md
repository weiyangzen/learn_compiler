# Research: sources/rust/src/tools/run-make-support/src/targets.rs

## Purpose
This module centralizes target and host predicate helpers used by run-make tests and wrapper code.

## Important APIs/Data Structures
Public APIs include `target`, Windows/MSVC/GNU/Win7/Darwin/AIX/ARM64EC predicates, `apple_os`, `uname`, and `llvm_components_contain`.

## Control Flow
Most helpers read the `TARGET` environment variable and perform string checks. `uname` runs or reads host platform information depending on implementation. LLVM component checks query configured LLVM capabilities and test for requested components.

## Dependencies
It depends on `env_var`, `Command`, std panic/process behavior, and wrapper utilities.

## Integration Points
Artifact naming, compiler extra flags, rustc wrapper behavior, and many tests branch on these predicates.

## Risks
String-based target matching can become stale or ambiguous. Host-vs-target decisions must be made carefully for cross-compilation tests.

## Test/Build Signals
Correctness is validated indirectly by cross-platform run-make tests choosing appropriate flags, names, and expected outputs.
