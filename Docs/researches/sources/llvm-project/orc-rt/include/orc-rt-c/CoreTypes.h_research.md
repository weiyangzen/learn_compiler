# Research: sources/llvm-project/orc-rt/include/orc-rt-c/CoreTypes.h

## Purpose
Defines foundational opaque C API reference types for ORC-RT.

## Important APIs/Data Structures
Introduces `orc_rt_ErrorRef` as an opaque error pointer where null means success, and `orc_rt_SessionRef` as an opaque reference to an `orc_rt::Session`.

## Control Flow
No runtime control flow; the header only wraps typedefs in C linkage macros.

## Dependencies
Depends on `orc-rt-c/ExternC.h` for C/C++ linkage handling.

## Integration Points
Included by C API headers such as `Error.h` and `WrapperFunction.h`, and by C++ `Session.h` for wrap/unwrap interop.

## Risks
The ownership model of opaque references is defined by higher-level APIs, not by this file. Null-as-success for errors must remain consistent across C and C++ wrappers.

## Test/Build Signals
Compile-only validation through any C or C++ source including ORC-RT C headers.
