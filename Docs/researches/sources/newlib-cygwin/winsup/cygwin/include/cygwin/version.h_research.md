# Research: sources/newlib-cygwin/winsup/cygwin/include/cygwin/version.h

## Purpose
Centralizes Cygwin DLL, API, shared-data, registry, cygdrive, and compatibility version constants used for ABI negotiation.

## Important APIs/Data Structures
Important declarations include functions none declared; structs none declared; typedefs none declared; and macros/constants `CYGWIN_VERSION_DLL_MAJOR`, `CYGWIN_VERSION_DLL_MINOR`, `CYGWIN_VERSION_DLL_MAKE_COMBINED(maj, min)`, `CYGWIN_VERSION_DLL_COMBINED`, `CYGWIN_VERSION_PER_PROCESS_API_VERSION_COMBINED(u)`, `CYGWIN_VERSION_USER_API_VERSION_COMBINED`, `CYGWIN_VERSION_CHECK_FOR_EXTRA_TM_MEMBERS`, `CYGWIN_VERSION_CHECK_FOR_CXX17_OVERLOADS(u)`, `CYGWIN_VERSION_API_MAJOR`, `CYGWIN_VERSION_API_MINOR`, `CYGWIN_VERSION_SHARED_DATA`, `CYGWIN_VERSION_DLL_IDENTIFIER`, `CYGWIN_VERSION_MOUNT_REGISTRY`, `CYGWIN_INFO_CYGWIN_REGISTRY_NAME`, `CYGWIN_INFO_INSTALLATIONS_NAME`, `CYGWIN_INFO_CYGDRIVE_DEFAULT_PREFIX`, `CYGWIN_VERSION_MAGIC(a, b)`, `CYGWIN_VERSION_MAGIC_VERSION(a)`. The header role is Cygwin-private public ABI include.

## Control Flow
At compile time, the include path has no local guard and is consumed as a forwarding or augmentation header; there is no runtime control flow in the header; its effect is compile-time constant, type, and layout selection.

## Dependencies
Cygwin runtime headers and Newlib type definitions.

## Integration Points
Integrates build-time feature selection and runtime ABI compatibility with Cygwin DLL loading, exported symbols, and version negotiation.

## Risks
macro value changes can silently alter caller behavior or wire-format interpretation.

## Test/Build Signals
compile a translation unit that includes this header under C and C++ modes when linkage guards are present; preprocessor tests should confirm important constants remain available with expected values.
