# Research: sources/llvm-project/openmp/libompd/gdb-plugin/ompd/ompd.py

## Purpose

This file is the main Python command layer for the OMPD GDB plugin. It registers the `ompd` command namespace and user-facing subcommands such as `ompd init`, `ompd threads`, `ompd parallel`, `ompd icvs`, `ompd bt`, `ompd step`, and the hidden `ompdtestapi` harness. Its job is to discover and load the runtime-provided OMPD library, construct an `ompd_address_space`, and turn low-level OMPD handle queries into debugger output.

## Important APIs/Data Structures

- Global plugin state: `addr_space`, `ff`, `icv_map`, `ompd_scope_map`, and `in_task_function`.
- GDB command classes: `ompd`, `ompd_init`, `ompd_threads`, `ompd_parallel_region`, `ompd_icvs`, `ompd_test`, `ompdtestapi`, `ompd_bt`, `ompd_taskframes`, and `ompd_step`.
- Helper functions: `print_parallel_region`, `curr_thread`, `print_and_exec`, `init_error`, and `main`.
- `TempFrameFunctionBp` and `ompd_step.TaskBeginBp` are custom temporary breakpoint helpers used to step past runtime frames.
- The command classes call Python wrappers from `ompd_handles.py`, especially `ompd_thread`, `ompd_task`, and `ompd_parallel`.

## Control Flow

`main()` constructs each command object so GDB can dispatch command names. `ompd init` first ensures the inferior is running, reads `ompd_dll_locations`, iterates candidate libraries, calls `ompdModule.ompd_open`, and on success creates `ompd_address_space()` plus a `FrameFilter`. Most other commands first call `init_error()` and then query the global `addr_space`.

`ompd threads` delegates to `addr_space.list_threads(True)`. `ompd parallel` gets the current thread, walks current and enclosing parallel handles, fetches nesting and team-size ICVs, then prints each OpenMP thread's state, wait id, task function, symbol, and source line. `ompd icvs` enumerates cached ICV metadata, chooses the correct scope handle, and prints numeric or string values depending on the ICV. `ompd bt` toggles the frame filter and lazily initializes a local ICV map. `ompd step` installs a temporary breakpoint on `ompd_bp_task_begin`, then runs `step`, `finish`, or `si` until it reaches a frame with source information.

## Dependencies

- GDB Python API: `gdb.Command`, `gdb.execute`, `gdb.parse_and_eval`, `gdb.Breakpoint`, frames, blocks, symbols, and selected thread state.
- `ompdModule`, the C extension that loads the OMPD shared library and exposes OMPD calls to Python.
- Listed plugin helpers: `ompd_address_space.py` for address-space state and `ompd_handles.py` for wrapper objects.
- `frame_filter.FrameFilter` is imported and controlled by `ompd bt`; it is an integration dependency but not part of this work item.

## Integration Points

`ompd_init` bridges the inferior's `ompd_dll_locations` symbol to `ompdModule.ompd_open` and then to `ompd_address_space`. The command implementations consume `ompd_address_space.icv_map`, `states`, and `threads`, and use `ompd_handles` objects to navigate current task, current parallel region, enclosing parallel regions, and implicit tasks. `ompdtestapi` maps command arguments directly to test functions exported from `ompdModule.c` and implemented in `ompdAPITests.c`.

## Risks

- The file stores debugger session state in globals, so reinitialization, inferior restart, or multi-inferior use can leave stale handles.
- Several broad `except:` blocks print tracebacks but continue or silently return, which can hide partial initialization and stale state.
- `ompd_icvs` only handles a subset of scopes and raises for unsupported ones; global and implicit-task scopes are not fully handled.
- `ompd_bt` checks `arg_list[1]` in the `"on continued"` branch without first requiring `len(arg_list) > 1`, so malformed input like `ompd bt on` is safe due to the earlier branch, but other lengths need careful maintenance.
- `ompd_step` depends on runtime breakpoint symbols and source line availability; optimized or stripped code can keep it in runtime frames or drive unexpected stepping behavior.

## Test/Build Signals

The file includes manual GDB usage notes for `ompd init` and `ompd threads`. Runtime signals are command output: successful `ompd init` prints that the OMPD library loaded, `ompd threads` classifies inferior threads, `ompd parallel` prints region tables, and `ompdtestapi <api>` routes to C API tests. It is not built by the libompd CMake target directly; it is loaded by GDB alongside the compiled `ompdModule` extension and a target OpenMP runtime exposing OMPD symbols.
