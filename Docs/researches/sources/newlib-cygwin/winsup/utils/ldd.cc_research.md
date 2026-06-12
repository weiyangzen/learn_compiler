# Research: sources/newlib-cygwin/winsup/utils/ldd.cc

## Purpose

`ldd.cc` implements Cygwin's `ldd` utility for printing DLL dependencies of executables and DLL-like files. It does this primarily by running the target under the Windows debugger to observe DLL load events, with a secondary static PE import parser for unresolved dependencies.

## Important APIs and Data Structures

`struct dlls` records loaded DLL base addresses and file handles collected from `LOAD_DLL_DEBUG_EVENT`. `struct filelist` tracks DLL basenames already printed to suppress duplicates. Static PE parsing uses Windows `IMAGE_DOS_HEADER`, `IMAGE_NT_HEADERS`, `IMAGE_SECTION_HEADER`, and `IMAGE_IMPORT_DESCRIPTOR`.

Runtime dependency discovery uses `CreateProcessW` with `DEBUG_ONLY_THIS_PROCESS`, `WaitForDebugEvent`, `ContinueDebugEvent`, `ReadProcessMemory`, `WriteProcessMemory`, `TerminateProcess`, `GetModuleFileNameExW`, and `GetFinalPathNameByHandleW`. Path presentation uses `cygwin_conv_path`, `realpath`, and `basename`.

## Control Flow

`main` sets a UTF-8-capable locale fallback, rejects currently unimplemented relocation/unused/verbose options, and calls `report` for each file. `report` resolves the input path, converts it to a Windows path, and starts a debuggee. Executables are run directly; `.dll`, `.oct`, and `.so` files are loaded by spawning the companion `ldh` helper.

During debug events, executable targets receive an `int3` breakpoint at their entry point after the initial process create event, so dependency loading can be observed without running normal program logic. Load-DLL events append to the DLL list. Breakpoints, missing DLLs, process exit, or noncontinuable exceptions trigger printing.

`print_dlls` prints observed modules and then, when process startup failed due to missing dependencies, calls `process_file`. The static parser maps the PE file, finds the import directory section, scans imported DLL names, searches for them on the DLL search path, and prints missing or unresolved entries with a ` (?)` suffix.

## Dependencies

The utility depends on Cygwin path conversion, Windows debugging APIs, PSAPI, PE image structures, `imagehlp.h`, and the companion `ldh` executable for DLL loading. It also assumes `cygwin1.dll` and Cygwin DLL search behavior when running targets under debug control.

## Integration Points

The output format is script-visible and modeled on Unix `ldd`: `name => path (base)`. The `load_dll` helper path rewrites the current executable name from `ldd` to `ldh`, tying this file to the MinGW utility build that provides `ldh`.

## Risks

Running an executable under a debugger can execute loader code and may have side effects before the inserted entry breakpoint. The static import parser uses `IsBadReadPtr` and raw mapped-file pointer arithmetic, so malformed PE files are a hazard. Several allocations in the DLL and duplicate-file lists are intentionally leaked until process exit. The options `-d`, `-r`, `-u`, and `-v` are advertised but mostly rejected or unimplemented.

## Test and Build Signals

Build validation requires Windows SDK headers, PSAPI, and Cygwin conversion APIs. Runtime tests should cover an executable with known DLLs, a DLL routed through `ldh`, missing dependencies, duplicate imports, non-PE input, multiple input files, unimplemented option diagnostics, and path conversion under non-ASCII filenames.
