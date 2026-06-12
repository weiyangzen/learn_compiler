# Research: sources/llvm-project/openmp/runtime/src/kmp_ftn_entry.h

## Purpose

`kmp_ftn_entry.h` is the shared implementation body for OpenMP Fortran runtime entry points. It is intentionally not a standalone header: it requires the including translation unit to define `FTN_STDCALL` and `KMP_FTN_ENTRIES`, and it expects `kmp_ftn_os.h` to have mapped generic `FTN_*` names to the actual public symbol spelling for a target ABI. The same implementation is reused for plain, appended underscore, uppercase, uppercase-appended, and stdcall forms.

The file bridges Fortran-visible `omp_*` and `kmp_*` APIs to the runtime's internal `__kmp*` and `__kmpc*` implementations. It also carries stub-library fallbacks under `KMP_STUB`, OMPT-aware paths under `OMPT_SUPPORT`, target/offload weak fallbacks, OpenMP memory-management and interop entry points, and version-symbol declarations.

## Important APIs and Data Structures

- Name/configuration macros: `FTN_STDCALL`, `KMP_FTN_ENTRIES`, `PASS_ARGS_BY_VALUE`, `KMP_DEREF`, `KMP_EXPAND_NAME`, and `KMP_EXPAND_NAME_IF_APPEND` control calling convention, symbol spelling, and Fortran pass-by-reference versus pass-by-value adaptation.
- Fortran entry families:
  - runtime tuning: `FTN_SET_STACKSIZE`, `FTN_GET_STACKSIZE`, `FTN_SET_BLOCKTIME`, `FTN_GET_BLOCKTIME`, `FTN_SET_LIBRARY`, `FTN_SET_DISP_NUM_BUFFERS`
  - affinity mask and affinity-format APIs: `FTN_SET_AFFINITY`, `FTN_CREATE_AFFINITY_MASK`, `FTN_SET_AFFINITY_FORMAT`, `FTN_CAPTURE_AFFINITY`
  - core OpenMP queries and ICV mutation: `FTN_SET_NUM_THREADS`, `FTN_GET_MAX_THREADS`, `FTN_SET_DYNAMIC`, `FTN_SET_NESTED`, `FTN_SET_SCHEDULE`, `FTN_GET_LEVEL`
  - places, teams, devices, pause-resource, task-priority, cancellation, and explicit-task queries
  - lock APIs: regular and nested locks, plus hint variants when `KMP_USE_DYNAMIC_LOCK` is enabled
  - memory-management APIs: allocator, memspace, submemspace, device allocator, and default allocator entries
  - interop APIs: local typedefs/enums for `omp_interop_t`, `omp_interop_property_t`, `omp_interop_rc_t`, and `omp_interop_fr_t`
- Helper data structures:
  - `ConvertedString` owns a temporary NUL-terminated C copy of a fixed-size Fortran string.
  - `kmp_stub_lock_t` models a minimal lock state for the stubs runtime.
- Important globals consumed from runtime state include `__kmp_init_serial`, `__kmp_init_middle`, `__kmp_init_parallel`, `__kmp_stksize`, `__kmp_dflt_blocktime`, `__kmp_blocktime_units`, `__kmp_threads`, `__kmp_affinity_format`, `__kmp_omp_cancellation`, and `__kmp_max_task_priority`.

## Control Flow

Most entry points follow a thin-wrapper pattern:

1. Select stub versus full runtime implementation with `#ifdef KMP_STUB`.
2. Convert Fortran argument passing through `KMP_DEREF` where needed.
3. Initialize runtime state lazily with `__kmp_serial_initialize()`, `__kmp_middle_initialize()`, `__kmp_entry_gtid()`, or `__kmp_entry_thread()`.
4. Delegate to an internal helper such as `__kmp_set_num_threads`, `__kmpc_bound_num_threads`, `__kmp_set_schedule`, `__kmpc_init_lock`, or `__kmpc_init_allocator`.

Several paths are more involved. `FTN_GET_THREAD_NUM` uses OS-specific fast paths for retrieving the global thread id, including TLS on Windows and optional thread-local `__kmp_gtid` on Linux/WASI. Affinity-format functions convert Fortran strings to C strings on input and pad/truncate C strings back into Fortran buffers on output. Device and interop functions weakly provide host-side fallbacks, probing libomptarget or later symbols with `KMP_DLSYM`/`KMP_DLSYM_NEXT` before returning host defaults.

Lock APIs emit OMPT return-address metadata when optional OMPT support is enabled, then call the corresponding `__kmpc_*lock*` routine. Stub lock operations mutate a small enum/int state directly and leave TODO comments for error reporting.

## Dependencies

The file includes or depends on:

- `kmp_stub.h` when building the stubs library.
- `kmp_i18n.h` for runtime diagnostics and `KMP_INFORM`.
- `kmp_io.h` and `kmp_str.h` for affinity-format buffer and string handling.
- `ompt-specific.h` for OMPT frame and return-address support.
- Mappings from `kmp_ftn_os.h`, supplied by the including translation unit.

Runtime calls referenced here include initialization, thread/team lookup, ICV accessors, allocator/memspace helpers, affinity helpers, target/offload dynamic symbol lookup, lock support, pause-resource support, and OMPT control-tool integration.

## Integration Points

`kmp_ftn_entry.h` is included by linkage-mode translation units such as `kmp_ftn_extra.cpp` and `kmp_ftn_stdcall.cpp`, after they define the ABI macros. It is tightly coupled to `kmp_ftn_os.h`: the OS header provides the public symbol name, while this header provides the function body.

The exported Fortran APIs integrate with the same runtime state that C and compiler-generated runtime calls use. For example, `FTN_SET_NUM_THREADS` updates the current thread's controls, `FTN_GET_MAX_THREADS` reads the current task ICVs, lock wrappers delegate to `__kmpc_*` lock functions, and device queries bridge to libomptarget if present.

Version-symbol declarations at the end connect the Fortran entry names to OpenMP ABI version labels such as `OMP_1.0`, `OMP_4.5`, `OMP_5.0`, and `OMP_6.0` when `KMP_USE_VERSION_SYMBOLS` is enabled.

## Risks

- ABI selection is macro-driven. A wrong `KMP_FTN_ENTRIES`, `FTN_STDCALL`, or include order can export the wrong symbol spelling or calling convention.
- `PASS_ARGS_BY_VALUE` changes function signatures for compatibility with GNU/MS codegen; mixing it incorrectly with a compiler ABI can corrupt arguments.
- Many paths rely on lazy initialization. Calling a query before the right runtime phase can change behavior or trigger initialization side effects.
- Device and interop fallback code depends on weak symbols and dynamic lookup. A misspelled lookup name or platform exclusion can silently degrade to host/default behavior.
- Fortran string handling is subtle: output buffers are space-padded, truncation intentionally preserves Fortran semantics, and affinity formatting must not overrun fixed buffers.
- Stub lock code is intentionally minimal and contains TODO comments for misuse diagnostics.

## Test/Build Signals

- A build failure with `#error The support file kmp_ftn_entry.h should not be compiled by itself.` indicates this file was compiled outside its required include context.
- ABI coverage should be validated by checking exported Fortran symbols for each `KMP_FTN_ENTRIES` mode and `USE_FTN_STDCALL` mode.
- Functional signals include Fortran OpenMP tests for ICV setters/getters, lock behavior, timing functions, affinity-format string padding/truncation, target/device fallback queries, allocator/memspace APIs, and OMPT-enabled control-tool/lock callbacks.
- Stub-library builds should verify the documented fallback values: single-thread answers, no devices, failed target copies, and no-op setters.
