# Research: sources/newlib-cygwin/winsup/cygwin/DevDocs/how-startup-shutdown-works.txt

## Purpose
This developer note documents startup and termination of Cygwin executables and Cygwin-based DLLs, dividing responsibility between CRT code linked into programs/DLLs and cooperative code inside `cygwin1.dll`.

## Important APIs/Data Structures
Named pieces include `__cygwin_dll_entry@12`, `cygwin_attach_dll`, `_cygwin_crt0_common`, `dll_dllcrt0`, `dll::init`, `dlls.dll_list::init`, `mainCRTStartup`, `cygwin_crt0`, `_dll_crt0`, `dll_crt0_1`, `__main`, `dll_global_dtors`, `cygwin_exit`, `_exit`, `do_exit`, `pinfo::exit`, and `ExitProcess`.

## Control Flow
Windows creates the address space and initial thread, calls static DLL `DllMain` functions under the loader lock, then enters CRT setup and `main`. Cygwin DLL process attach wraps user `DllMain`, caches it in a per-process structure, and may defer it until Cygwin initialization is complete. Executables enter through CRT startup, call into Cygwin, run deferred DLL initialization and constructors, call `main`, then exit through Cygwin termination paths. DLL unload runs detach hooks, removes atexit handlers, and runs destructors. Graceful executable exits run atexit and stdio cleanup before `do_exit`; abort/direct exit skip some graceful steps.

## Dependencies
The flow depends on Windows loader behavior, compiler/linker entry specs, Cygwin CRT library files, `dll_init.cc`, `cygwin_dll.h`, atexit machinery, and process metadata.

## Integration Points
Startup/shutdown order touches DLL constructors/destructors, fork handling, exception setup, POSIX process cleanup, tty/session cleanup, child signaling, and final OS process termination.

## Risks
User `DllMain` runs under loader-lock constraints unless deferred. Static destructors only run during graceful exits, not `_exit`, `_Exit`, abort, unhandled signal, or unhandled exception paths. Ordering between statically linked DLLs, dlopen'd DLLs, and application constructors is subtle.

## Test/Build Signals
Signals include executable startup to `main`, Cygwin-based DLL load/unload, dlopen/dlclose, constructor/destructor ordering, return-from-main, `exit`, `_exit`, abort, unhandled exception, and loader-lock-sensitive DLL behavior.
