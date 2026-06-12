# Research: sources/newlib-cygwin/winsup/cygwin/dcrt0.cc

## Purpose

`dcrt0.cc` is the main startup and shutdown body for the Cygwin DLL. It initializes process state, handles fork/spawn/exec startup information, builds `argv`, runs constructors and premain hooks, sets up TLS, signals, cygheap, descriptors, locale, tty state, and finally calls user `main` or returns for dynamic loading.

## Important APIs/Data Structures

- Startup entry points: `dll_crt0_0`, `dll_crt0_1`, `_dll_crt0`, `dll_crt0`, and `cygwin_dll_init`.
- Constructor/destructor helpers: `do_global_ctors`, `do_global_dtors`, and `__main`.
- Argument helpers: `insert_file`, `quoted`, `globify`, and `build_argv`.
- Compatibility checks: `check_sanity_and_sync`, `multiple_cygwin_problem`, and `get_cygwin_startup_info`.
- Child startup handlers: `child_info_fork::alloc_stack`, `child_info_fork::handle_fork`, `child_info_spawn::get_parent_handle`, and `child_info_spawn::handle_spawn`.
- Exit/fatal APIs: `do_exit`, `cygwin_exit`, `_exit`, `vapi_fatal`, and `api_fatal`.
- C++ exit wrappers: `cygwin__cxa_atexit` and `cygwin_atexit`.
- Global state includes `envc`, `envp`, `child_proc_info`, and `jit_debug`.

## Control Flow

`dll_crt0_0` performs very early setup: initializes `wincap`, program name, Cygwin child startup info, Windows directory paths, debug environment, error mode, process locking, reentrancy pointers, main thread handle, process token privileges, devices, global DLL constructors, `cygthread`, cygheap/memory or child fork/spawn handling, thread interface, main TLS pointer, signal processing, and vectored continue handling.

`_dll_crt0` controls stack setup. For normal process startup it moves the main stack into Cygwin's managed thread-stack region using `create_new_main_thread_stack`; for fork children it reconstructs the copied parent stack. It resets the floating-point environment and enters `dll_crt0_1` through `_main_tls->call`.

`dll_crt0_1` completes runtime startup. It inherits the exec signal mask, initializes signal processing for dynamically loaded cases, enables placeholder compatibility, checks `per_process` versioning, initializes malloc and shared user data, protects the main thread handle, initializes cwd and pthread main thread, handles fork longjmp if needed, initializes stdio reentrancy, process info, descriptors, locale, user info, resource limits, tty session, and command-line arguments. If no parent supplied `argv`, it reads `GetCommandLineW`, converts it, expands `@file` arguments, and optionally globs wildcard arguments for non-Cygwin parents.

It then runs first-half premain hooks, initializes standard fds, sets program invocation names and the thread name, installs the XDR warning printer, marks initialization complete, initializes loaded DLLs, runs second-half premain hooks, and either returns for dynamic loading or calls user `main` with a copied `argv`, then exits through `cygwin_exit`.

Fork handling copies DLL/user data and bss from the parent, restores process pipe handles, runs PE relocations, fixes memory mappings, and reserves DLL address space. Spawn/exec handling fixes cygheap/memory, duplicates or creates process info handles, imports `argv`/environment/fd state, reattaches children for exec, and fixes signal and lock state.

Shutdown through `do_exit` advances `exit_state` in phases: ignore selected signals, close all files, terminate cygthreads, send SIGHUP/SIGCONT to affected process groups/session foreground groups, and exit process info with the encoded status.

## Dependencies

- Cygwin internals: cygheap, pinfo, sigproc, dtable, fhandler, path, shared info, dll list, heap/malloc, TLS path buffers, exception handling, resource limits, tty, and child info structures.
- Windows/NT APIs: startup info, process/thread handles, tokens, file I/O, module names, error modes, vectored handlers, stack/virtual memory operations, and environment variables.
- newlib/libc APIs: `_reent`, `__sinit`, locale, glob, constructors/destructors, `atexit`, `__cxa_atexit`, and `exit`.
- Related listed files: `create_posix_thread.cc` for stack relocation, `cygthread.cc` for helper-thread initialization/shutdown, `cygtls.cc` for `_main_tls->call`, and `cygxdr.cc` for XDR diagnostics.

## Integration Points

- Called from `crt0.c` through `cygwin_crt0` and from dynamic loaders through `cygwin_dll_init`.
- Owns the transition from Windows process startup to POSIX-like Cygwin process state.
- Coordinates fork/spawn/exec child state transfer from `STARTUPINFO.lpReserved2`.
- Splits premain hook execution into two halves around stdio setup and DLL initialization.
- Sets global program invocation names and the main thread name for diagnostics.
- Registers C++ destructors and DSO-aware `atexit` behavior for loaded DLLs.

## Risks

- Startup order is highly constrained; malloc, cygheap, signals, descriptors, locale, and constructors each depend on earlier state.
- Stack relocation and fork stack reconstruction are architecture and TEB sensitive.
- Command-line parsing must balance Cygwin shell behavior, Windows shell quoting, wildcard expansion, and nested `@file` expansion.
- Fork handling copies raw memory ranges and must avoid allocating into DLL address ranges before reservations are made.
- Exit sequencing must avoid using descriptors, signal infrastructure, or helper threads after their phase has been torn down.
- Multiple-Cygwin-version detection can be bypassed with environment variables, which is useful for testing but dangerous in production.

## Test/Build Signals

- Startup smoke tests should cover normal Cygwin parent, non-Cygwin parent command line, spawn, exec, fork, and dynamic `LoadLibrary` initialization.
- Argument tests should cover quotes, Windows paths, wildcard globbing, escaped `@`, nested `@file`, and max nesting failure.
- Fork tests should validate stack restoration, copied data/bss, mmap fixup, and process pipe setup.
- Exit tests should verify signal ignoring, fd close, helper thread termination, process group/session SIGHUP behavior, and encoded `_exit` status.
- Build signals include `per_process` size/version checks and architecture-specific stack-switch assembly.
