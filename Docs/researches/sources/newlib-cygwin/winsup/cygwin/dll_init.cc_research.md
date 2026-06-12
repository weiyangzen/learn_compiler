# Research: sources/newlib-cygwin/winsup/cygwin/dll_init.cc

## Purpose

`dll_init.cc` maintains Cygwin's process-local DLL registry and startup/shutdown lifecycle for Cygwin-aware and native DLLs. It identifies modules, records constructor/destructor metadata, orders DLLs by dependencies, handles dynamic-load reference counting coordination, and restores DLL mappings after `fork` so a child process sees DLLs at the same addresses as the parent.

## Important APIs/Data Structures

- Global `dll_list dlls` is the authoritative list of tracked modules.
- `dll_list` methods include path normalization, lookup, allocation, append, dependency population, topological sort, init, detach, self tracking, fork reservation, and fork reload.
- `dll` records store module name, NT path, handle/base address, count, type, image size, preferred base, dependency list, forkable name, and `per_process` metadata.
- `per_module::run_ctors` and `per_module::run_dtors` execute module constructor/destructor arrays.
- `dll_dllcrt0`, `dll_dllcrt0_1`, `cygwin_detach_dll`, and `dlfork` are exported integration hooks called from DLL startup/shutdown or external users.
- `DLL_SELF`, `DLL_LINK`, `DLL_LOAD`, and `DLL_NATIVE` distinguish main/cygwin modules, linked Cygwin DLLs, dynamically loaded Cygwin DLLs, and native DLLs.

## Control Flow

DLL name normalization uses `form_ntname` to convert Win32 drive/UNC/long paths into NT-style paths and `form_shortname` to reverse that when the loader needs a short path. `dll_list::alloc` obtains the module filename, normalizes it, selects a matching rule based on DLL type, and either refreshes an existing record or allocates a new one from the DLL heap.

Linked DLL initialization flows through `dll_list::init`: `track_self` records `cygwin1.dll` and the main executable, then linked DLLs are initialized by running constructors and their per-module `main`. Dynamically loaded DLLs enter through `dll_dllcrt0_1` after `LoadLibrary`, where the code decides linked versus loaded state, performs sanity/runtime relocation setup, allocates the `dll` record, and initializes if safe.

`dll_global_dtors` runs destructors in reverse list order during normal exit unless a fork is in progress. `dll_list::detach` finds the DLL by return address/module base, calls `__cxa_finalize` when needed, runs Cygwin destructors, unlinks the record, adjusts `loaded_dlls`, and frees storage.

Fork recovery first releases forkable resources and marks `in_load_after_fork`. If reload is required, `load_after_fork_impl` tries to reload native and dynamically loaded DLLs at the same addresses. It may reserve address ranges around wrong mappings, retry recursively, and finally restore Windows loader reference counts or pinning state.

Dependency sorting uses `populate_deps` to read PE import tables, converts imported module names to wide names, links to tracked DLLs, and then `topsort`/`topsort_visit` rebuilds the list in dependency-before-dependent order. Dynamically loaded DLLs are additionally made dependent on earlier dynamic loads to preserve load order across fork.

## Dependencies

- Windows memory and loader APIs: `GetModuleFileNameW`, `LoadLibraryW`, `LoadLibraryExW`, `FreeLibrary`, `GetModuleHandle`, `VirtualAlloc`, `VirtualFree`, `VirtualQuery`.
- PE parsing via `pefile` and image directory structures.
- Cygwin process/module ABI: `per_process`, `per_module`, `__cygwin_user_data`, `_pei386_runtime_relocator`, `check_sanity_and_sync`.
- Cygwin heaps and synchronization: `cmalloc`, `crealloc`, `cfree`, `muto dll_list::protect`, guard methods.
- Fork globals and failure paths: `__in_forkee`, `fork_info->abort`, `cygwin_finished_initializing`.

## Integration Points

- `dlfcn.cc` relies on `dlls.find`, `dlls.alloc`, and `dlls.detach` for `dlopen`/`dlclose` reference accounting and native DLL tracking.
- Process startup calls `dll_list::init`; DLL startup calls `dll_dllcrt0`; DLL detach calls `cygwin_detach_dll`.
- Fork code depends on `reserve_space`, `load_after_fork`, dependency ordering, and exact address matching.
- C++ destructor handling integrates with `__cxa_finalize` to avoid running destructors after an unloaded `dlopen`ed DLL has been removed.

## Risks

- Fork safety depends on DLLs loading at identical addresses; ASLR, rebasing, and occupied address ranges can force fatal aborts.
- Dependency sorting handles cycles only as a partial order; cycles are tolerated but arbitrary ordering can still matter for constructors or destructors.
- Matching rules differ for linked, loaded, self, and native modules; incorrect type classification can merge distinct DLLs or fail fork reload.
- `dll_list::alloc` runs under loader-lock-like conditions and uses a static path buffer; it assumes no parallel callers.
- The code deliberately aborts on many fork-reload failures, preferring process death to unsafe child state.

## Test/Build Signals

- Build signals include consistency between `dll_init.h`, `perprocess.h`, PE header helpers, and fork globals.
- Runtime tests should cover linked DLL constructors, dynamically loaded Cygwin DLL constructors/destructors, native DLL `dlopen`, repeated `dlopen` counts, `RTLD_NODELETE` pinning, `dlclose` from destructor paths, and global destructor ordering.
- Fork tests should include dynamically loaded DLLs, native DLLs, non-preferred-base mappings, dependency chains, and failure diagnostics recommending rebase when same-address mapping fails.
