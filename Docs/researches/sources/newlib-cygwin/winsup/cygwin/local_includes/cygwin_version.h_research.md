# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/cygwin_version.h

## Purpose

`cygwin_version.h` declares Cygwin DLL version and shared-data metadata for internal and external consumers. It exposes a function to access shared information and a structured version record with API, DLL, shared-data, mount-registry, build-date, and identifier fields.

## Important APIs and Data Structures

- `cygwin_getshared()` returns a `shared_info *` for programs that need shared data.
- `cygwin_version_info` contains API major/minor, DLL major/minor, shared-data version, mount-registry version, DLL build date, and `shared_id`.
- `cygwin_version` is the exported structured version instance.
- `cygwin_version_strings` points to the version string block.

## Control Flow

Code includes `<cygwin/version.h>` for public version constants, then reads `cygwin_version` or calls `cygwin_getshared()` when it needs runtime version/shared-data information. The data is exposed with C linkage.

## Dependencies

The header depends on `<cygwin/version.h>`, `CYGWIN_VERSION_DLL_IDENTIFIER`, and the forward-declared `shared_info` class.

## Integration Points

It integrates Cygwin DLL internals, compatibility checks, and tools that inspect shared Cygwin state. The shared identifier ties the DLL version to shared-memory naming and compatibility behavior.

## Risks

Version fields are compatibility contracts. Incorrect `shared_data` or identifier values can cause incompatible processes to attach to the same shared region or reject valid ones. The structure layout is externally visible through C linkage, so field changes require compatibility care.

## Test and Build Signals

Build signals include successful inclusion by C and C++ consumers. Runtime signals include tools reporting correct DLL/API versions, processes attaching only to compatible shared data, and build-date/version strings matching the built DLL.
