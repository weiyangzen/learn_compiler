# Research: sources/llvm-project/openmp/tools/multiplex/tests/custom_data_storage/first-tool.h

## Purpose
This header defines the first OMPT tool used by the custom data storage multiplex test. It wraps callback-printing handlers so the owning tool sees its own data slot while the nested tool receives a separate client slot through custom multiplex hooks.

## Important APIs/data structures
It includes `callback.h` under `_TOOL_PREFIX " _first_tool:"`, defines `CLIENT_TOOL_LIBRARIES_VAR` as `CUSTOM_DATA_STORAGE_TOOL_LIBRARIES`, and defines custom thread, parallel, and task get/delete macros before including `ompt-multiplex.h`. `custom_data_pair_t` stores `own_data` and `client_data`. Local wrapper callbacks use `get_own_ompt_data`, `allocate_data_pair`, and `free_data_pair`.

## Control flow
Initialization first calls the callback helper's `ompt_initialize`, saves the real `ompt_get_thread_data`, overrides `ompt_get_thread_data` with an own-data shim, and registers many callback wrappers. Begin callbacks allocate a pair where appropriate, translate incoming data pointers to the owning slot, and delegate to callback-printing handlers. End callbacks translate data before printing; cleanup is delegated through the custom delete macros used by the multiplexer.

## Dependencies
The header depends on `omp-tools.h`, `callback.h`, and `ompt-multiplex.h`. It relies on OMPT callback types, `malloc`, `free`, `printf`, `exit`, and callback helper globals such as `ompt_initialize`, `ompt_set_callback`, and `ompt_get_task_info`.

## Integration points
This is the owning tool loaded by `OMP_TOOL_LIBRARIES`. The multiplexer loads the second tool from `CUSTOM_DATA_STORAGE_TOOL_LIBRARIES` and uses the custom accessor macros from this file to split data.

## Risks
Custom ownership is delicate: every allocated thread/task/parallel pair must be freed exactly once. `on_cds_ompt_callback_flush` appears self-recursive after translating `thread_data`, which would be risky if that callback were invoked. The file also assumes callback helper symbol names and mutable OMPT function pointers.

## Test/build signals
The companion `.c` test checks this tool's `_first_tool` output, data ids in ancestry queries, callback registration success, and runtime shutdown output.
