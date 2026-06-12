# Research: sources/llvm-project/openmp/runtime/src/kmp_ftn_os.h

## Purpose

`kmp_ftn_os.h` maps generic `FTN_*` and `KMP_API_NAME_GOMP_*` identifiers to concrete exported symbol names. It is a macro catalog used by the Fortran entry implementation and the GNU `GOMP_*` compatibility implementation. The file does not implement behavior; it supplies ABI spelling.

## Important APIs and Data Structures

The file defines four Fortran naming blocks selected by `KMP_FTN_ENTRIES`:

- `KMP_FTN_PLAIN`: lower-case symbols without trailing underscore, for example `omp_get_num_threads`.
- `KMP_FTN_APPEND`: lower-case symbols with trailing underscore, for example `omp_get_num_threads_`.
- `KMP_FTN_UPPER`: upper-case symbols without trailing underscore, for example `OMP_GET_NUM_THREADS`.
- `KMP_FTN_UAPPEND`: upper-case symbols with trailing underscore, for example `OMP_GET_NUM_THREADS_`.

Each block maps a broad API surface:

- Intel/KMP extension APIs: stack size, blocktime, library mode, warnings, affinity masks, memory allocation wrappers, and cancellation status.
- OpenMP runtime APIs: thread/team queries, dynamic/nested/schedule controls, lock APIs, timing APIs, device APIs, places/proc-bind APIs, teams APIs, task/event APIs, allocator/memspace APIs, affinity-format APIs, pause-resource APIs, display-env, explicit-task, and interop APIs.
- Some target APIs are only mapped in `KMP_STUB` sections because the full runtime expects C target functions or weak libomptarget definitions elsewhere.

The `GOMP_*` section maps `KMP_API_NAME_GOMP_*` identifiers to GNU libgomp compatibility symbol names, covering barriers, critical, loops, parallel regions, sections, tasks, cancellation, target/teams, taskloop, doacross, reductions, allocator functions, and versioned GOMP 5.x entry points.

## Control Flow

There is no runtime control flow. Preprocessor flow selects exactly the naming map for the active Fortran ABI and then unconditionally provides GNU compatibility name macros. Downstream files use `KMP_EXPAND_NAME(...)` around these macros where symbol decoration or aliasing is needed.

## Dependencies

The header requires:

- `KMP_FTN_ENTRIES` constants such as `KMP_FTN_PLAIN`, `KMP_FTN_APPEND`, `KMP_FTN_UPPER`, and `KMP_FTN_UAPPEND`.
- Feature macros such as `KMP_USE_DYNAMIC_LOCK` and `KMP_STUB` to decide which optional names exist.
- Including translation units to provide actual function bodies or declarations after macro expansion.

## Integration Points

`kmp_ftn_entry.h` uses this header's `FTN_*` mappings to emit Fortran ABI variants from one function body. `kmp_gsupport.cpp` uses the `KMP_API_NAME_GOMP_*` mappings to define libgomp-compatible public entry points while still wrapping names in the runtime's `KMP_EXPAND_NAME` convention.

The header is therefore an ABI integration point. It is where OpenMP runtime source-level function identities become externally linkable names for Fortran compilers and GCC-compatible OpenMP code generation.

## Risks

- Missing a mapping for a newly implemented `FTN_*` entry creates compile failures in `kmp_ftn_entry.h` or missing exported symbols.
- Inconsistent mappings across plain, appended, uppercase, and uppercase-appended blocks can create platform-specific link failures.
- Target and allocator APIs are partially guarded by `KMP_STUB`; changing those guards can create duplicate definitions or missing fallback symbols.
- The GOMP mapping list must track `kmp_gsupport.cpp`. A name mismatch changes the public compatibility ABI.

## Test/Build Signals

- Preprocessor or compile failures in `kmp_ftn_entry.h` usually signal a missing or misspelled `FTN_*` mapping.
- Symbol-table checks should confirm the exact casing and underscore convention for each `KMP_FTN_ENTRIES` mode.
- GNU compatibility builds should export the `GOMP_*` names listed in this header, with version-symbol declarations supplied by `kmp_gsupport.cpp` when enabled.
