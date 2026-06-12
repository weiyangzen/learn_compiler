# Research: sources/uclibc-ng/ldso/ldso/dl-array.c

## Purpose
Runs ELF `.init_array` and `.fini_array` callbacks for loaded modules and the main application.

## Important APIs/Data Structures
Exports `_dl_run_init_array`, `_dl_app_init_array`, `_dl_run_fini_array`, `and _dl_app_fini_array. Uses struct elf_resolve`, `dynamic_info[DT_INIT_ARRAY]`, `DT_INIT_ARRAYSZ`, `DT_FINI_ARRAY`, `DT_FINI_ARRAYSZ`, `DL_RELOC_ADDR`, `and DL_CALL_FUNC_AT_ADDR`.

## Control Flow
Init arrays are relocated through the module load address and invoked in ascending order. Fini arrays are relocated and invoked in reverse order. Application wrappers call the same helpers on `_dl_loaded_modules`.

## Dependencies
Depends on `ldso.h`, module load-address macros, and architecture-specific function-call wrappers, especially for FDPIC ports.

## Integration Points
Called during loader startup and shutdown paths to honor ELF constructor/destructor arrays.

## Risks
Invalid dynamic array sizes or addresses would cause calls through bad pointers. Ordering is intentionally forward for init and reverse for fini.

## Test/Build Signals
Runtime validation includes constructors and destructors in DSOs and the main executable running in expected order across normal and FDPIC architectures.
