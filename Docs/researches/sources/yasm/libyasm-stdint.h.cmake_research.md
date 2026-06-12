# Research: sources/yasm/libyasm-stdint.h.cmake

## Purpose
This is a CMake-configured header template that provides `uintptr_t` and symbol export/import decoration for libyasm builds. It fills the role of a portable stdint/export header in CMake builds.

## Important APIs/Data Structures
Important macros are `HAVE_STDINT_H`, `BUILD_SHARED_LIBS`, `BUILD_SHARED_LIBS_UNDEF`, and `YASM_LIB_DECL`. It may include `<stdint.h>` or `<vadefs.h>`, or typedef `uintptr_t` to `unsigned long` for fallback paths.

## Control Flow
The preprocessor includes `<stdint.h>` when configured, handles MSVC-specific `uintptr_t` definition when no stdint header is present, otherwise falls back to `unsigned long`. If `BUILD_SHARED_LIBS` was not already defined, the template may define it temporarily via CMake substitution and then undefine it later. `YASM_LIB_DECL` becomes `__declspec(dllexport)` or `__declspec(dllimport)` for Windows shared libraries, otherwise empty.

## Dependencies
It depends on CMake `#cmakedefine` substitution and compiler/platform macros such as `_MSC_VER`, `_WIN64`, `_WIN32`, `YASM_LIB_SOURCE`, and `BUILD_SHARED_LIBS`.

## Integration Points
Generated `libyasm-stdint.h` is included by `libyasm.h`, plugin code, and library implementation files. It controls ABI decoration for public libyasm symbols in shared Windows builds.

## Risks
The fallback `uintptr_t` typedef to `unsigned long` may be wrong on unusual LLP64/non-MSVC platforms without stdint. The temporary `BUILD_SHARED_LIBS` define/undef block must not leak build-system state into consumers.

## Test/Build Signals
CMake configuration should generate a usable `libyasm-stdint.h`. Build signals include static and shared builds on Unix and Windows, with public headers compiling from both library source and external consumer translation units.
