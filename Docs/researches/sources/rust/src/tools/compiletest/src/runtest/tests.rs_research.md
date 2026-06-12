# Research: sources/rust/src/tools/compiletest/src/runtest/tests.rs

## Purpose
This file unit-tests platform-output normalization used by compiletest comparisons. It focuses on converting Windows-style path separators in likely paths while preserving ordinary escape sequences in diagnostic text and code snippets.

## Important APIs/Data Structures
- `TestCx::normalize_platform_differences` is tested directly from the child test module.
- Test cases cover `$DIR`, `$BUILD_DIR`, paths with dashes, underscores, spaces, quotes, no extensions, and escaped text that should remain unchanged.

## Control Flow
The single test calls the normalization function with representative inputs and checks exact output strings. Cases are grouped around path-like text first and non-path escape sequences later.

## Dependencies
It depends on `super::*` so private `TestCx` methods are visible in the test module.

## Integration Points
The tested function is used by `normalize_output` before expected-output comparison for UI, rustdoc, MIR, and other compiletest modes. These unit cases protect against accidental broadening of the path regex.

## Risks
- The test covers hand-picked heuristics, not every compiler diagnostic shape.
- It validates behavior independent of JSON escaping mode, which is handled in `normalize_output`.
- The regex intentionally cannot detect all paths, so new path formats may require added cases.

## Test/Build Signals
Passing compiletest unit tests signal that common Windows path normalization stays stable and does not corrupt escaped newlines, braces, or bracket text.
