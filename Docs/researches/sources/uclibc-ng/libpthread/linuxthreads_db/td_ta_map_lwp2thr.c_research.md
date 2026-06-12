# Research: sources/uclibc-ng/libpthread/linuxthreads_db/td_ta_map_lwp2thr.c

## Purpose
Which thread is running on an lwp?. This file provides the `td_ta_map_lwp2thr` operation in the LinuxThreads thread-debug library.

## Important APIs/Data Structures
Primary API is `td_ta_map_lwp2thr`. Important local symbols/data references include `num`, `td_ta_map_lwp2thr`, `pthread_handle_struct`, `_pthread_descr_struct`.

## Control Flow
The function follows the thread-db pattern: `ps_pdread`, `ta_ok`, `LOG`. It logs the operation when debugging is enabled, validates thread-agent or thread-handle state where needed, reads or writes target process state through process-service callbacks, and returns a `td_err_e` status.

## Dependencies
Depends on `thread_dbP.h`, public `thread_db.h`, `proc_service.h`, LinuxThreads target descriptor definitions from `internals.h`, and symbol addresses cached by `td_ta_new` when target memory is accessed.

## Integration Points
Exported through `libthread_db` and called by debuggers to inspect or control LinuxThreads inferiors. It composes with the shared agent list, process-service callback table, and target libpthread symbols.

## Risks
Target process state is a moving snapshot, so thread creation, exit, event updates, and descriptor reuse can race debugger reads. Many process-service failures collapse to coarse `TD_ERR` results, limiting diagnostics.

## Test/Build Signals
Built automatically by `linuxthreads_db/Makefile.in` wildcard source selection. Exercise it through debugger attach tests using valid handles, stale handles, live thread churn, and process-service failure injection.
