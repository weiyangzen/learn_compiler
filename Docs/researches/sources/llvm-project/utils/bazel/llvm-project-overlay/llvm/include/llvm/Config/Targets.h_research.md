# Research: sources/llvm-project/utils/bazel/llvm-project-overlay/llvm/include/llvm/Config/Targets.h

## Purpose
Provides an empty `llvm/Config/Targets.h` for Bazel builds because target-selection macros are supplied elsewhere by the Bazel `@llvm-project//llvm:config` target.

## Important APIs/data structures
The file exports no macros directly.  Its compatibility contract is that includes of `llvm/Config/Targets.h` succeed.

## Control flow
No executable or preprocessor logic appears beyond comments.

## Dependencies
Depends on Bazel build rules injecting the actual target `#define`s.  LLVM code that includes this header must also compile with those defines present when needed.

## Integration points
It decouples source includes from Bazel's target configuration mechanism and replaces a generated CMake header with an include placeholder.

## Risks
Missing Bazel defines can silently produce builds with no enabled targets if consumers rely on this file for content.  Drift from CMake-generated `Targets.h` is possible when new target macros are added.

## Test/build signals
Successful Bazel builds of target registry code and tests that initialize compiled targets are the useful validation signals.
