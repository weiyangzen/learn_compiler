# Research: sources/llvm-project/openmp/libompd/gdb-plugin/ompd/ompd_address_space.py

## Purpose

This file models one debugged OpenMP process address space for the GDB plugin. It initializes OMPD through `ompdModule`, owns cached OpenMP thread wrappers, tracks state and ICV enumerations, and reacts to debugger stop events to discover new OpenMP threads or run OMPT-versus-OMPD consistency checks.

## Important APIs/Data Structures

- `ompd_scope` enum mirrors OMPD scope ids for global, address-space, thread, parallel, implicit-task, and task scopes.
- `ompd_address_space` stores `addr_space`, `threads`, `states`, `icv_map`, `ompd_tool_test_bp`, `scope_map`, and `sched_map`.
- Lifecycle methods: `__init__`, `handle_stop_event`, `add_thread`, `save_thread_object`, `get_thread`, and `get_curr_thread`.
- Enumeration methods: `get_icv_map` and `enumerate_states`.
- Reporting and validation methods: `list_threads` and `compare_ompt_data`.

## Control Flow

Construction calls `ompdModule.call_ompd_initialize()` and stores the returned address-space capsule. It then connects `handle_stop_event` to `gdb.events.stop`, installs an internal breakpoint on `ompd_bp_thread_begin`, and optionally installs an internal breakpoint on `ompd_tool_break` if the symbol exists.

When `ompd_bp_thread_begin` stops the inferior, `handle_stop_event` adds the selected thread to `threads` and continues execution. When `ompd_tool_break` fires, it invokes `compare_ompt_data()` and continues. `list_threads()` walks GDB inferior threads, compares them with the tracked OpenMP thread map, and optionally prints OMPD state names. `compare_ompt_data()` ensures thread/state/ICV caches are ready, reads a target-side `thread_data` structure through GDB, and compares OMPT observations with values fetched by OMPD APIs.

## Dependencies

- GDB Python events, breakpoints, selected thread, selected inferior, and expression evaluation.
- `ompdModule` for OMPD initialization and calls such as thread handle lookup, ICV enumeration, state enumeration, current task/parallel handles, state, and tool data.
- `ompd_handles.py` for `ompd_thread`, `ompd_task`, and `ompd_parallel` wrappers.
- Target runtime symbols: `ompd_bp_thread_begin`, optional `ompd_tool_break`, and optional OMPT test data named `thread_data`.

## Integration Points

`ompd.py` creates one `ompd_address_space` during `ompd init` and later uses its `threads`, `states`, `icv_map`, and current-thread helpers. `ompdModule.c` supplies all OMPD capsule-returning calls and expects callback functions from `ompd_callbacks.py` for target reads and thread-context mapping. The OMPT comparison path is an integration test bridge between this Python debugger state and target-side instrumentation in the runtime/test program.

## Risks

- Thread handles are cached by GDB thread number and are not invalidated on all continue, restart, or thread-exit events.
- `handle_stop_event` automatically continues after internal breakpoints, which is correct for discovery but can surprise users if a breakpoint misfires or an exception path occurs.
- `compare_ompt_data()` assumes the target has a `thread_data` value with expected fields; missing or type-shifted fields are partly guarded, but expression-evaluation errors can still surface.
- The scheduler modifier parsing assumes a comma-separated ICV string with a second token.
- `enumerate_states()` starts at hard-coded state id `0x102`, so runtime enum contract changes would affect state map completeness.

## Test/Build Signals

Useful runtime signals are `Initialized ICV map successfully for checking OMP API values.`, verbose `ompd threads` output, and `OMPT-OMPD mismatch` diagnostics from `compare_ompt_data()`. This file is not compiled by CMake; it is exercised inside GDB after the Python extension and OMPD shared library are available.
