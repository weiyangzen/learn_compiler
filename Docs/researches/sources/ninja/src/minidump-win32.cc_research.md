# Research: sources/ninja/src/minidump-win32.cc

## Purpose
Provides MSVC-only crash dump creation for serious Ninja failures on Windows.

## Important APIs/Data Structures
- `CreateWin32MiniDump(_EXCEPTION_POINTERS*)` writes a dump file in the temp directory.
- Dynamically resolved `MiniDumpWriteDumpFunc` avoids a hard dependency on DbgHelp at load time.
- `MINIDUMP_EXCEPTION_INFORMATION` carries exception context when available.

## Control Flow
The function builds a temp filename using the process id, deletes any prior dump, loads `dbghelp.dll`, resolves `MiniDumpWriteDump`, creates the output file, writes a dump with data segments and handle data, closes the file, and reports success or errors.

## Dependencies
Compiled only under `_MSC_VER`; depends on Windows, DbgHelp types, and `util.h` logging/error helpers.

## Integration Points
`ninja.cc` calls this from terminate and exception handlers around `real_main` on MSVC builds.

## Risks
Failure paths return after logging but do not always free the loaded DLL. Dump creation can fail due to temp path, permissions, missing DbgHelp, or handler context.

## Test/Build Signals
No unit test. Build signal is MSVC compilation; runtime signal is a `ninja_crash_dump_<pid>.dmp` warning after forced crash handling.
