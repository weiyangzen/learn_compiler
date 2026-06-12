# Research: sources/pkgconf/libpkgconf/libpkgconf-api.h

## Purpose
`libpkgconf-api.h` centralizes symbol visibility for exported libpkgconf APIs across static, Windows DLL, and ELF shared-library builds.

## Important APIs/data structures
The only public macro is `PKGCONF_API`. It expands to nothing for `PKGCONFIG_IS_STATIC`, to `__declspec(dllexport)` or `__declspec(dllimport)` on Windows depending on `LIBPKGCONF_EXPORT`/`DLL_EXPORT`, and to `__attribute__((visibility("default")))` on other shared builds.

## Control flow
The preprocessor chooses one visibility branch at compile time. There is no runtime behavior.

## Dependencies
This file has no included dependencies. It is itself included by `libpkgconf.h`, which prefixes exported declarations with `PKGCONF_API`.

## Integration points
Meson installs this header with the public libpkgconf headers. Every exported function declaration in `libpkgconf.h` relies on this macro to become visible from the shared library, especially when libtool export-regex behavior is unavailable.

## Risks
Incorrect build defines can invert DLL import/export semantics on Windows or hide all APIs in shared-library builds. Static consumers must define `PKGCONFIG_IS_STATIC` consistently with the library they link.

## Test/build signals
Build validation should include static and shared builds, Windows DLL import/export compilation, and symbol-table inspection on ELF platforms to confirm `pkgconf_*` APIs are visible while internal helpers remain hidden.
