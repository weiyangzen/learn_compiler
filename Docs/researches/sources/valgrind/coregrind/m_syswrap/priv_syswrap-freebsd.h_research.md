# Research: sources/valgrind/coregrind/m_syswrap/priv_syswrap-freebsd.h

## Purpose
This header declares FreeBSD-specific syscall wrappers and thread/fork helper APIs. It is the FreeBSD declaration catalog that allows syscall tables to bind FreeBSD syscall numbers to Valgrind `before`/`after` wrapper functions.

## Important APIs/Data Structures
The file imports `priv_types_n_macros.h` and relies on `DECL_TEMPLATE(freebsd, name)` for wrapper prototypes. It declares clone/fork-style helpers: `ML_(start_thread_NORETURN)`, `ML_(allocstack)`, `ML_(call_on_new_stack_0_1)`, `ML_(do_fork)`, `ML_(do_vfork)`, and `ML_(do_rfork)`.

The wrapper declarations cover process control, file and filesystem calls, sockets, IPC, signals, capabilities, jail/rctl, `*at` calls, aio, kqueue, timerfd, and newer FreeBSD additions such as `copy_file_range`, `close_range`, `fspacectl`, and `kcmp`.

## Control Flow
There is no executable flow in the header. The declaration order and comments mirror FreeBSD syscall numbering and historical compatibility entries. Conditional sections, especially `VGP_arm64_freebsd`, select architecture-specific wrappers or omit legacy ABI wrappers.

## Dependencies
The header depends on `priv_types_n_macros.h`, `config.h`, `ThreadId`, `SysRes`, and FreeBSD target macros. It also depends on syscall table sources to include the same declarations and map them with `BSDX_`/`BSDXY` or generic wrapper macros.

## Integration Points
FreeBSD syscall table implementation files use these prototypes to populate wrapper entries. The fork/thread helpers integrate FreeBSD process creation with Valgrind scheduler and stack setup. The file also complements FreeBSD assembly syscall trampolines, which return carry and second-result information consumed by wrapper status handling.

## Risks
The catalog is highly version-sensitive: syscall numbers, compatibility names, and backports can diverge between FreeBSD releases. Conditional ARM64 differences can accidentally leave a wrapper undeclared or misdeclared. Because declarations are broad, stale prototypes may compile until a table entry or wrapper definition mismatches.

## Test/Build Signals
Useful build signals are successful FreeBSD builds on amd64 and arm64 with no missing wrapper symbols. Runtime signals include syscall table lookup tests, fork/vfork/rfork behavior, socket/IPС wrappers, capability/jail calls, and regression coverage for compatibility syscall names.
