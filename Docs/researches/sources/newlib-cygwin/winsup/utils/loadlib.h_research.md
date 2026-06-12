# Research: sources/newlib-cygwin/winsup/utils/loadlib.h

## Purpose

`loadlib.h` wraps `LoadLibraryA/W` so Cygwin utilities load system DLLs from the Windows system directory and reduce exposure to current-directory DLL search hijacking. It special-cases `cygwin1.dll`, which cannot be handled by simply prepending the system directory.

## Important APIs and Data Structures

The only function is static `_load_sys_library(const wchar_t *dll)`. It caches the system directory in `sysdir`, dynamically resolves `SetDllDirectoryW`, and constructs a full `dllpath` for system libraries. The header then redefines `LoadLibraryW(d)` and `LoadLibraryA(d)` to call `_load_sys_library`.

## Control Flow

On first use, `_load_sys_library` calls `GetSystemDirectoryW` and appends a backslash. It then lazily resolves `SetDllDirectoryW` from `kernel32.dll`; when available, it calls it with an empty string to remove the current directory from the DLL search path. For `cygwin1.dll`, it calls `LoadLibraryExW` without system-directory prefixing. For other DLLs, it prefixes the cached system directory and calls `LoadLibraryExW` with `LOAD_WITH_ALTERED_SEARCH_PATH`.

## Dependencies

The header depends on `<windows.h>` and `<wchar.h>`. It is designed for C/C++ utility source files that call `LoadLibraryA` or `LoadLibraryW`.

## Integration Points

Because it redefines `LoadLibraryW` and `LoadLibraryA`, including this header affects all subsequent calls in a translation unit. It is a defensive integration layer for utilities that dynamically load Windows system DLLs.

## Risks

The macro redefinition is broad and can surprise code that intentionally wants default Windows DLL search behavior. `dllpath` is limited to `MAX_PATH`, and the code assumes the caller passes a simple DLL name rather than an arbitrary path. The `LoadLibraryA` macro uses wide literal concatenation, so it only works for literal arguments, not runtime `char *` strings.

## Test and Build Signals

Build checks should include translation units calling both `LoadLibraryW(L"name.dll")` and `LoadLibraryA("name.dll")`. Runtime tests should verify system-directory loading, `cygwin1.dll` special handling, and behavior on systems where `SetDllDirectoryW` is unavailable.
