# Research: sources/llvm-project/openmp/tools/multiplex/ompt-multiplex.h

## Purpose
This header implements a header-only OMPT tool multiplexer. A tool includes it, the header renames that tool's `ompt_start_tool`, loads an optional client tool from an environment variable, and returns a combined OMPT tool result that forwards supported callbacks to both tools.

## Important APIs/data structures
Key APIs are the replacement `ompt_start_tool`, `ompt_multiplex_initialize`, `ompt_multiplex_finalize`, `ompt_multiplex_own_set_callback`, `ompt_multiplex_client_set_callback`, lookup shims for `ompt_set_callback`, `ompt_get_task_info`, `ompt_get_thread_data`, and `ompt_get_parallel_info`, and per-event callback wrappers. `ompt_multiplex_callbacks_t` stores registered own/client callbacks. `ompt_multiplex_callback_implementation_status_t` caches runtime registration status. `ompt_multiplex_data_pair_t` splits one OMPT data pointer into own and client `ompt_data_t` slots unless custom accessors are supplied.

## Control flow
Startup initializes verbose logging, scans `CLIENT_TOOL_LIBRARIES_VAR`, uses `dlopen`/`dlsym` to find a nested `ompt_start_tool`, then calls the renamed own tool start function. During initialization it captures runtime OMPT functions, initializes registration status to `-1`, calls own and client initializes with different lookup shims, and registers multiplex wrappers lazily when either tool requests a callback. Each wrapper maps data pointers to own/client views, calls the own callback, calls the client callback, and frees or delegates cleanup on end events.

## Dependencies
The header depends on `dlfcn.h`, `errno.h`, `inttypes.h`, `omp-tools.h`, `omp.h`, `stdio.h`, `string.h`, and optionally `execinfo.h`. It also uses `malloc`, `free`, `exit`, `getenv`, and `strdup`, so consumers rely on compatible C runtime declarations through included headers or surrounding build flags.

## Integration points
Integrators must define `CLIENT_TOOL_LIBRARIES_VAR` directly or via `OMPT_MULTIPLEX_TOOL_NAME`. They may define custom get/delete macros for thread, parallel, and task data. Runtime integration happens through OMPT's standard start-tool, callback, and lookup interfaces.

## Risks
The header has process-global static state, so it assumes one active multiplex instance. Data-pair allocation/free order is subtle, especially with custom accessors and final callbacks. The colon-separated library scan has platform assumptions. Callback support is limited to the event list macro, so new OMPT callbacks require list and wrapper updates.

## Test/build signals
The multiplex tests compile tools with this header and verify two tools both receive ordered callback output. Build success also depends on dynamic loading support and an OpenMP runtime that implements the registered OMPT callbacks.
