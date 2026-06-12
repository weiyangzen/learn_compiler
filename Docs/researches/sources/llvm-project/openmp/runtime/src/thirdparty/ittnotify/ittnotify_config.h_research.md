# Research: sources/llvm-project/openmp/runtime/src/thirdparty/ittnotify/ittnotify_config.h

## Purpose

`ittnotify_config.h` is the internal platform and runtime-state configuration header for the vendored ITT notification implementation. It centralizes OS, platform, architecture, calling-convention, inline, dynamic-library, mutex, string, thread, atomic, version, and global-state definitions used by the ITT loader/runtime code behind the public `ittnotify.h` API.

## Important APIs and Data Structures

- Platform macros define `ITT_OS_*`, `ITT_PLATFORM_*`, `UNICODE`, `ITTAPI_CDECL`, `STDCALL`, `ITTAPI`, `LIBITTAPI`, `ITT_INLINE`, and `ITT_INLINE_ATTRIBUTE`.
- Architecture macros define `ITT_ARCH_IA32`, `ITT_ARCH_IA32E`, `ITT_ARCH_IA64`, `ITT_ARCH_ARM`, `ITT_ARCH_PPC64`, `ITT_ARCH_ARM64`, `ITT_ARCH_VE`, `ITT_ARCH_S390X`, and inferred `ITT_ARCH`.
- C/C++ and version helpers include `ITT_EXTERN_C*`, `ITT_TO_STR`, `ITT_BUILD_ASSERT`, `ITT_MAGIC`, `API_VERSION_BUILD`, `API_VERSION_NUM`, and `API_VERSION`.
- OS abstraction typedefs map `lib_t`, `TIDT`, and `mutex_t` to `HMODULE`/`DWORD`/`CRITICAL_SECTION` on Windows and `void *`/`pthread_t`/`pthread_mutex_t` on POSIX.
- OS abstraction macros wrap dynamic symbol loading, library loading/unloading, mutex operations, system error retrieval, safe-ish string helpers, string duplication, thread ID lookup, thread yield, and atomic increment.
- Runtime state types include `__itt_collection_state`, `__itt_thread_state`, `__itt_thread_info`, `__itt_api_info_20101001`, `__itt_api_info`, `__itt_counter_info_t`, and `__itt_global`.
- Allocation macros `NEW_THREAD_INFO_*`, `NEW_DOMAIN_*`, `NEW_STRING_HANDLE_*`, `NEW_COUNTER_*`, and `NEW_HISTOGRAM_*` create and append runtime list nodes for ASCII and wide-character variants.

## Control Flow

The header first derives OS and platform from compiler predefined macros, then selects headers and calling conventions. It derives architecture similarly and defines C linkage macros. Version constants and `ITT_MAGIC` identify the runtime ABI/state block. The Windows branch maps loader, mutex, string, thread, and atomic operations to Win32 APIs. The POSIX branch maps them to `dlopen`/`dlsym`/`dlclose`, recursive `pthread_mutex_t` initialization, libc string functions, `pthread_self()`, `sched_yield()`, and architecture-specific fetch-add code.

At runtime, implementation code is expected to keep an `__itt_global` instance with initialization counters, mutex, loaded library handle, error handler, DLL path list, API table, and linked lists of threads, domains, string handles, counters, and histograms. The `NEW_*` macros allocate nodes, duplicate names, initialize reserved fields, and append them to the relevant tail/list pointer. `DL_SYMBOLS` and `PTHREAD_SYMBOLS` gate whether weak POSIX dynamic-loading and pthread symbols are available.

## Dependencies

The file depends on C headers (`stddef.h`, `stdint.h`, `wchar.h` conditionally), Windows `<windows.h>` and `<tchar.h>` on Windows, and POSIX `<dlfcn.h>` and `<pthread.h>` outside Windows. POSIX code also assumes libc functions such as `malloc`, `strdup`, `strlen`, `strncpy`, `strcmp`, `sched_yield`, and `errno` are available through surrounding implementation includes. It includes `ittnotify_types.h` for `__itt_group_id`, and it references public/private structures such as `__itt_domain`, `__itt_string_handle`, and `__itt_histogram` that are defined by the ITT headers using this configuration.

## Integration Points

This header is consumed by the ITT implementation files that initialize API stubs, load collector libraries, maintain shared ITT global state, and service public calls declared in `ittnotify.h`. It bridges platform-specific loader/thread/mutex primitives into uniform `__itt_*` macros used by the runtime. It also integrates with optional SDL string helper macros, weak POSIX linking, the ITT group table (`__itt_api_info`), and version reporting through the `API_VERSION` constants.

## Risks

The POSIX `__itt_mutex_init` macro calls `__itt_report_error`, so implementation files must declare that helper before expanding the macro. Weak declarations for `dlopen`, pthread functions, and related availability checks are linker- and platform-sensitive. The architecture detection assigns the same numeric value to `ITT_ARCH_VE` and `ITT_ARCH_S390X`, which can be harmless if only equality to the selected macro is used but is risky for code that treats numeric IDs as unique. Inline assembly for IA-32/IA-32E fetch-add and `__sync_fetch_and_add` fallbacks must remain valid for supported compilers. The `NEW_COUNTER_W` macro tests `name` before duplicating `domain`, which may drop a non-null domain when the counter name is null. Allocation macros do not report allocation failure, so callers must tolerate missing list entries.

## Test and Build Signals

Build signals include clean compilation across Windows, Linux/POSIX, macOS, FreeBSD, 32-bit x86, x86_64, ARM, ARM64, PPC64, VE, and s390x configurations where supported. POSIX builds should validate both strong and weak availability of dynamic-loader and pthread symbols, recursive mutex initialization, and atomic increment compilation. Runtime signals include successful collector library load/unload, symbol lookup, error reporting on failed pthread setup, correct `__itt_global` initialization, stable linked-list insertion for threads/domains/string handles/counters/histograms, and correct no-crash behavior when optional weak symbols are absent.
