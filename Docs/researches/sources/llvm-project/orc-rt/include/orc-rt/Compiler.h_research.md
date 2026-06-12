# Research: sources/llvm-project/orc-rt/include/orc-rt/Compiler.h

## Purpose
Centralizes compiler, visibility, nodiscard, branch prediction, and weak-import macros for ORC-RT.

## Important APIs/Data Structures
Defines `ORC_RT_INTERFACE`, `ORC_RT_HIDDEN`, `ORC_RT_IMPORT`, `ORC_RT_HAS_CPP_ATTRIBUTE`, `ORC_RT_NODISCARD`, `ORC_RT_LIKELY`, `ORC_RT_UNLIKELY`, and `ORC_RT_WEAK_IMPORT`.

## Control Flow
Preprocessor branches select Windows versus non-Windows linkage, available C++ attributes, builtin branch prediction, and platform weak import behavior.

## Dependencies
Depends on compiler/platform predefined macros and `__has_builtin`/`__has_cpp_attribute` support.

## Integration Points
Included by error handling and wrapper code to keep ABI and diagnostics consistent across the runtime.

## Risks
Non-Windows `ORC_RT_INTERFACE` uses `extern "C"` unconditionally, so this macro is C++-oriented. Attribute detection behavior differs across compilers and language modes.

## Test/Build Signals
Cross-platform compile coverage and exported-symbol checks validate these macros.
