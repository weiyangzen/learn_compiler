# Research: sources/llvm-project/openmp/libompd/src/omp-debug.h

## Purpose
This header is the central private/public bridge for LLVM libompd's debugger-facing implementation. It publishes OMPD/OpenMP version constants, wires OMPD callback access, includes `omp-tools.h` and `ompd-types.h`, and defines the concrete handle structures used by implementation files that need to traverse target OpenMP runtime state.

## Important APIs/Data Structures
- `OMPD_VERSION`, `OMPD_DLL_VERSION`, `OMPD_IMPLEMENTS_OPENMP`, and TR version macros encode debugger/runtime API compatibility.
- `initTypeSizes(ompd_address_space_context_t *)` declares target primitive-size initialization used by address-space setup.
- Static `callbacks` stores the active `ompd_callbacks_t` table for memory allocation, symbol lookup, and target memory reads.
- `OMPD_CALLBACK` wraps callback calls and propagates non-`ompd_rc_ok` status.
- `OMPD_GET_VALUE` combines `symbol_addr_lookup` and `read_memory` for target symbol reads.
- Handle structs: `ompd_address_space_handle_t`, `ompd_thread_handle_t`, `ompd_parallel_handle_t`, and `ompd_task_handle_t` carry address-space context, device kind, target handles, lightweight-taskteam handles, and thread contexts.
- `__ompd_init_icvs` and `__ompd_init_states` initialize module-local callback access in the ICV and state implementation files.

## Control Flow
Consumers include this header, call the appropriate `__ompd_init_*` entry with an OMPD callback table, and then use handles plus callback macros to inspect target runtime memory. The task-handle constructor initializes target addresses to `OMPD_SEGMENT_UNSPECIFIED`/zero, creating a clearly invalid-but-safe default state.

## Dependencies
The file depends on `omp-tools.h` for OMPD/OMPT base types, `ompd-types.h` for OMPD constants, C++ `<cstdlib>`, and the callback table supplied by a debugger integration. Its handle layouts are consumed by `omp-icv.cpp`, `omp-state.cpp`, and other libompd source files.

## Integration Points
This header is included by the libompd implementation and is part of the ABI-sensitive boundary between debugger code, GDB plugin logic, and target runtime inspection helpers. The callback table must match the OpenMP Tools Debugging API expected by the loaded runtime.

## Risks
The global static `callbacks` pointer is header-defined, so each translation unit gets its own copy; every implementation file that uses it must be initialized explicitly. The handle structs expose raw target addresses and assume target runtime layouts stay compatible with the casts used elsewhere. `OMPD_GET_VALUE` assumes callback pointers are valid and returns early from the enclosing function, so misuse outside functions returning `ompd_rc_t` would be unsafe.

## Test/Build Signals
Build coverage comes from libompd sources compiling against this header. Runtime signals are the OMPD API tests and GDB-driven examples under `libompd/test`, which exercise initialized callbacks, handle creation, memory reads, version queries, ICV access, and state enumeration.
