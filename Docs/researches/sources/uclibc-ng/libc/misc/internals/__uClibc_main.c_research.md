# Research: sources/uclibc-ng/libc/misc/internals/__uClibc_main.c

## Purpose
`__uClibc_main.c` is the central uClibc runtime startup and shutdown unit called by architecture-specific crt code before application `main`.

## Important APIs/Data Structures
- Global state includes `_pe_secure`, `__libc_stack_end`, `__environ/environ`, `__pagesize`, `__uclibc_progname`, `optional __progname/__progname_full`, `__app_fini`, `and __rtld_fini`.
- `__uClibc_init` initializes page size, TLS, pthread minimal state, stack canary, locale, and stdio.
- `__uClibc_fini` runs application and runtime finalizers.
- `__uClibc_main` wires argv/envp/auxv, security checks, program names, constructors, errno cleanup, and finally calls `main` then `exit`.
- Helpers include FDPIC init-array calls, `not_null_ptr`, `__check_one_fd`, `and static __check_suid`.
- Weak pthread mutex/cleanup stubs avoid pulling full pthreads into single-threaded static binaries.

## Control Flow
`__uClibc_main` records the stack end, stores runtime finalizer hooks, derives `__environ` from `argv`, parses auxv in static builds, calls `__uClibc_init`, updates page size from the loader, performs secure-execution fd checks for stdin/stdout/stderr, sets program-name globals, registers finalizers, runs preinit/init arrays and app init hooks, clears errno and h_errno, and invokes the application main. Native-thread cancellation builds wrap main in a cleanup jump buffer and thread-exit path before calling `exit`; simpler builds call `exit(main(...))` directly.

## Dependencies
- Startup ABI from architecture crt1 code.
- Dynamic loader state such as `_dl_pagesize`, `_dl_secure`, `_dl_auxvt`, `and _dl_aux_init`.
- Optional TLS, native threads, pthread, SSP, locale, stdio, ctor/dtor, FDPIC, and shared-flat configuration macros.
- System calls/library APIs including `getuid`, `geteuid`, `getgid`, `getegid`, `fcntl`, `open`, `abort`, `strrchr`, `and exit`.
- Listed errno/h_errno accessor files and locale initialization wrappers.

## Integration Points
- This is the bridge between low-level process entry and the user application.
- Initializes libc subsystems early enough for constructors and shared libraries to use them.
- Coordinates static versus shared startup responsibilities with the dynamic loader.
- Protects setuid/setgid or loader-secure programs from starting with closed standard fds.

## Risks
- Initialization ordering is fragile: TLS, pthread locks, SSP canaries, locale, and stdio must be ready before constructors use them.
- Static link weak stubs must not accidentally force pthread dependencies or hide real pthread implementations.
- Secure fd checks abort if `/dev/null` does not occupy the intended descriptor, so descriptor state is critical.
- FDPIC function descriptor handling uses architecture-specific assumptions.
- Ctor/dtor arrays must run in the correct order for static, shared, and shared-flat formats.
- Native-thread cancellation cleanup must not exit the whole process while other threads remain.

## Test/Build Signals
- Static and shared libc builds should compile this object with stack protector disabled as directed by the makefile.
- Startup tests should verify envp derivation, empty environment handling, program invocation names, constructor/destructor order, errno/h_errno zeroing before main, and finalizer execution.
- Security tests should run setuid-like or `_dl_secure` paths with closed standard descriptors.
- Threaded builds should exercise minimal pthread initialization and main-thread cancellation cleanup.
