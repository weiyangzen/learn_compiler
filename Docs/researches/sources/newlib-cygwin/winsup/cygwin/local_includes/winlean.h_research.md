# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/winlean.h

Purpose: Provides Cygwin's controlled, lean inclusion of Windows headers. It sets import-control macros, suppresses intrusive Windows documentation macros when needed, fills missing filesystem constants, adjusts domain-name length, and blocks accidental use of `GetWindowsDirectory`.

Important APIs/data structures: Defines `WIN32_LEAN_AND_MEAN` and many `_ADVAPI32_`-style macros to prevent conflicting imported declarations with Cygwin autoloaded symbols. It conditionally undefines `IN`, `OUT`, `OPTIONAL`, `NOTHING`, and `CRITICAL` after including Windows headers if Cygwin had to introduce them. It includes `<windows.h>`, `<wincrypt.h>`, `<lmcons.h>`, and `<ntdef.h>`. It defines missing `FILE_SUPPORTS_*`, recall attribute, RID, and exception constants, overrides `DNLEN` to 31, and maps `GetWindowsDirectoryW/A` to invalid names.

Control flow: No runtime flow. The header shapes compile-time namespace/import behavior before the rest of Cygwin sees Windows declarations.

Dependencies: Depends on MinGW-w64 Windows headers and GCC diagnostics pragmas.

Integration points: `winsup.h` includes this as the standard Windows-header entry point. Almost all Windows API use inside Cygwin relies on the definitions established here.

Risks: Import-control macros are required to avoid multiple-definition errors with autoloading; changing them can break linking. Undefining Windows macros must preserve any user-provided definitions. Redefining `GetWindowsDirectory` intentionally turns accidental use into compile failure.

Test/build signals: Build across supported MinGW-w64 versions is the main signal. Link tests should catch duplicate imports. Compile tests should verify missing constants are available and accidental `GetWindowsDirectory*` calls fail.
