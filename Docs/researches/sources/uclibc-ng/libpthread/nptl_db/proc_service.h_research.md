# Research: sources/uclibc-ng/libpthread/nptl_db/proc_service.h

## Purpose

`proc_service.h` declares the process-service callback ABI that a debugger must provide to libthread_db.

## Important APIs/Data Structures

Important types are `psaddr_t`, `ps_err_e`, and the opaque `struct ps_prochandle`. Important callbacks include `ps_pdread`, `ps_pdwrite`, `ps_lgetregs`, `ps_lsetregs`, `ps_lgetfpregs`, `ps_lsetfpregs`, `ps_getpid`, `ps_pglobal_lookup`, and optional `ps_get_thread_area`.

## Control Flow

There is no implementation flow in the header. libthread_db calls these functions to inspect or modify the inferior process, and debugger code supplies the implementations.

## Dependencies

It depends on `sys/procfs.h`, `sys/types.h`, and target register-set types such as `prgregset_t` and `prfpregset_t`.

## Integration Points

This header is the boundary between libthread_db and GDB-like process control. All target memory and register access in the listed `td_*` files flows through this ABI.

## Risks

Incomplete callback implementations limit debugger features. Missing `ps_get_thread_area` makes some TLS/thread-self discovery modes return `TD_NOCAPAB`, and partial register operations can surface as `TD_ERR` or `TD_PARTIALREG` in callers.

## Test/Build Signals

Signals are successful compilation by debugger integrations and runtime attachment where symbol lookup, memory reads, register reads, and process ID queries work.
