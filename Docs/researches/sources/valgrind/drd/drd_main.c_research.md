# Research: sources/valgrind/drd/drd_main.c

## Purpose
`drd_main.c` is DRD's Valgrind tool entry point. It registers tool metadata, command-line options, instrumentation, error handling, core memory/thread callbacks, malloc wrappers, and module initialization/cleanup.

## Important APIs/Data Structures
Important local functions include `DRD_(process_cmd_line_option)`, usage printers, core memory callbacks, memory start/stop helpers, relocation suppression, stack and signal-stack handlers, thread create/exit callbacks, `DRD_(post_clo_init)`, `DRD_(fini)`, and `drd_pre_clo_init`. The final macro `VG_DETERMINE_INTERFACE_VERSION(drd_pre_clo_init)` exposes the tool to Valgrind.

## Control Flow
During pre-command-line initialization, the file sets tool details, registers basic tool functions, command-line handling, XML output support, error handlers, memory trackers, thread trackers, atfork child cleanup, malloc wrappers, bitmap initialization, client request handling, suppression/client-object/thread initialization, and environment-variable overrides. During execution, core callbacks translate memory reads/writes, allocation/deallocation, stack growth/shrink, signal delivery, and thread lifecycle into DRD state updates. At finalization, optional statistics are printed and bitmap module state is cleaned up.

## Dependencies
This file depends on nearly all DRD subsystems: barriers, client objects, client requests, condition variables, errors, hb annotations, load/store instrumentation, malloc wrappers, mutexes, rwlocks, segments, semaphores, suppressions, and threads. It also uses Valgrind APIs for options, tool registration, memory tracking, stack tracking, debug info, address-space validation, and replacement malloc.

## Integration Points
`drd_load_store.c` is registered as the instrumentation callback. `drd_error.c` is registered for tool errors. `drd_clientreq.c` is initialized for client requests. Core memory events call `DRD_(trace_load)`, `DRD_(trace_store)`, `DRD_(thread_stop_using_mem)`, `DRD_(clientobj_stop_using_mem)`, and suppression cleanup. Command-line options configure tracing and thresholds across the subsystem modules.

## Risks
Initialization order matters: bitmap, request, suppression, client-object, and thread modules must be ready before client code runs. Memory cleanup must coordinate thread bitmaps, client objects, and suppressions or stale state can cause false races. Stack and alternate signal-stack handling is subtle because DRD optionally suppresses stack races. Relocation-section suppression is platform/linker-sensitive.

## Test/Build Signals
End-to-end DRD runs are the main signal: option parsing, XML output, malloc/free tracking, thread lifecycle, signal delivery, stack handling, and race reporting all pass through this file. `--drd-stats=yes` and Valgrind `--stats` exercise the final statistics path.
