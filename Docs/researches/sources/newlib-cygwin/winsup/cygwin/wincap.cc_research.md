# Research: sources/newlib-cygwin/winsup/cygwin/wincap.cc

## Purpose
Detects the running Windows version and process/host architecture, then selects a capability table used throughout Cygwin for OS feature gates and workarounds.

## Important APIs/data structures
Defines static `wincaps` tables for Windows 8.1, Windows 10 releases, Windows 11, and Windows 11 24H2; defines shared global `wincapc wincap` and implements `wincapc::init`.

## Control flow
`init` is idempotent, reads system and version data, corrects build numbers with `RtlGetNtVersionNumbers`, chooses a table by build threshold, records server status, formats OS name, probes `IsWow64Process2`, and reads the Cygwin image machine from PE headers.

## Dependencies
Depends on `miscfuncs.h`, `security.h`, `ntdll.h`, `memory_layout.h`, Win32/NT version APIs, PE headers, and `__image_base__`.

## Integration points
`wincap` gates filesystem, console, network, memory, architecture, and security behavior; `uname.cc` reads OS/build/machine information from it.

## Risks
Incorrect build thresholds or capability bits can enable unsupported APIs or disable needed workarounds across filesystem, console, network, and security code.

## Test/build signals
Build signal is initialization of the shared `.cygwin_dll_common` object; runtime signal comes from feature-specific tests on multiple Windows builds.
