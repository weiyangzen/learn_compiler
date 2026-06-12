# Research: sources/llvm-project/orc-rt/include/orc-rt-c/ExternC.h

## Purpose
Provides macros for C linkage and strict-prototype diagnostic handling in ORC-RT C headers.

## Important APIs/Data Structures
Defines `ORC_RT_C_STRICT_PROTOTYPES_BEGIN`, `ORC_RT_C_STRICT_PROTOTYPES_END`, `ORC_RT_C_EXTERN_C_BEGIN`, and `ORC_RT_C_EXTERN_C_END`.

## Control Flow
Preprocessor logic enables clang diagnostic push/pop and strict-prototype errors, then wraps declarations in `extern "C"` only in C++ mode.

## Dependencies
Depends on compiler predefined macros such as `__clang__` and `__cplusplus`.

## Integration Points
Used by all ORC-RT C API headers to keep symbols linkable from C and C++.

## Risks
The strict-prototype pragma is clang-specific and intentionally empty elsewhere, so warning enforcement differs by compiler. Macro misuse can leave diagnostics or `extern "C"` scopes unbalanced.

## Test/Build Signals
C and C++ compile checks of C API headers are the main validation signal.
