# Research: sources/newlib-cygwin/include/gdb/callback.h

## Purpose
Defines host callback support for simulators and remote-target syscall emulation. It lets a simulator ask host/GDB code to perform file, console, time, pipe, and process-like operations on behalf of target code.

## Important APIs/Data Structures
`CB_TARGET_DEFS_MAP` maps host values to target values. `host_callback` contains function pointers for file I/O, stdio, stat/lstat/fstat, truncate, pipe, quit polling, lifecycle, formatted output, and error handling, plus fd maps, pipe buffers, syscall/errno/open/signal maps, `stat_map`, target endian, target integer size, and a magic field. `CB_SYSCALL` stores syscall number, arguments, results, errno, scratch fields, and target memory callbacks. `CB_SYS_*` constants define canonical syscall numbers.

## Control Flow
Simulators initialize a `host_callback`, decode target traps into `CB_SYSCALL`, translate target values using maps, call callback methods, then write results and errno back to the simulated target.

## Dependencies
Includes `ansidecl.h`, `<stdarg.h>` when needed, and `bfd.h` for `enum bfd_endian`.

## Integration Points
Used by simulator common code, remote-sim implementations, testsuite syscall support, and GDB console/error plumbing.

## Risks
Host/target value translation is architecture-sensitive. File descriptor buddy/pipe state must stay coherent. `error` is noreturn for GCC builds, and misuse can bypass cleanup.

## Test/Build Signals
Signals include simulator builds, syscall emulation tests for open/read/write/stat/pipe, endian/stat layout tests, fd leak checks, and target errno translation tests.
