# Research: sources/newlib-cygwin/winsup/cygwin/DevDocs/how-autoload-works.txt

## Purpose
This developer note explains Cygwin's Win32 API autoloading scheme: lazy binding through generated or macro-defined stubs in `autoload.cc` so Cygwin can run across Windows versions with different exported API sets.

## Important APIs/Data Structures
The document names `autoload.cc`, `LoadModule`, `GetProcAddress`, and macro families such as `LoadDLLfuncEx2`, `LoadDLLfuncEx`, and `LoadDLLfunc`. The key conceptual data structure is an autoload stub that initially resolves a function and then patches itself to jump directly to the resolved target.

## Control Flow
The first call to an autoloaded function enters a stub. The stub loads the containing system DLL if needed, resolves the function address, and patches the stub for subsequent calls. If resolution fails, the stub either terminates fatally or returns a predefined failure value and sets Windows error `ERROR_PROC_NOT_FOUND`, depending on how the macro was declared.

## Dependencies
The mechanism depends on Windows DLL loading semantics, Cygwin's `autoload.cc`, and correct parameter-byte counts in the `LoadDLLfunc*` macro invocations.

## Integration Points
Most w32api calls used by `cygwin1.dll` are expected to go through autoload stubs. The design reduces startup DLL loading and supports a single Cygwin DLL across Windows platforms with varying API availability.

## Risks
Adding a new Win32 API use without adding an autoload stub can break linking or runtime compatibility. Incorrect parameter block length or fatal/nonfatal choice can corrupt calls or change error behavior. Self-patching stub logic is low-level and architecture-sensitive.

## Test/Build Signals
Build signals include successful generation/compilation of autoload declarations. Runtime signals include first-call resolution, subsequent direct-call speed, and graceful nonfatal behavior for unavailable APIs on older Windows versions.
