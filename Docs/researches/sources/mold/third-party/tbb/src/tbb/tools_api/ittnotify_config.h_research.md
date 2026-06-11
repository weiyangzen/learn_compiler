# Research: sources/mold/third-party/tbb/src/tbb/tools_api/ittnotify_config.h

Source group: `group-007408-cecba3983e36`
Grouped report: `Docs/researches/groups/group-007408-cecba3983e36_research.md`

## `sources/mold/third-party/tbb/src/tbb/tools_api/ittnotify_config.h`
- Purpose: configuration and portability substrate for the ITT API implementation, defining platform/arch detection, calling conventions, OS abstraction macros, weak-link behavior, runtime-global structures, and allocation helpers.
- Important configuration: repeats OS/platform selection macros and adds architecture IDs (`ITT_ARCH_*` including x86, ARM, PPC64, ARM64, LoongArch64, S390X, HPPA, RISC-V64), `API_VERSION_BUILD`/`API_VERSION_NUM`/`API_VERSION`, `ITT_MAGIC`, build-assert helpers, and `ITT_EXTERN_C` macros.
- OS abstraction layer: on Windows maps mutex, library loading, string, thread ID, yield, and interlocked operations to WinAPI; on POSIX maps to `dlopen/dlsym/dlclose`, recursive `pthread_mutex_*`, `sched_yield`, and atomic builtins or inline asm (`xadd` on IA32/IA32E). POSIX declarations are marked weak so the library can tolerate absent symbols.
- Internal state/ABI: defines `__itt_thread_info`, `__itt_api_info_20101001`, `__itt_api_info`, `__itt_counter_info_t`, and especially `__itt_global`, which stores versioning, init flags, mutex/lib handles, API list pointers, and linked lists of threads/domains/strings/counters/histograms/metadata.
- Helper macros: `NEW_THREAD_INFO_*`, `NEW_DOMAIN_*`, `NEW_STRING_HANDLE_*`, `NEW_COUNTER_*`, `NEW_HISTOGRAM_*`, and `NEW_COUNTER_METADATA_*` allocate and append linked-list nodes, duplicating strings with `__itt_fstrdup`.
- Dependencies: standard C/POSIX/Windows headers, `ittnotify_types.h`, and finally `ittnotify.h`, so this file is both lower-level config and a central internal definition header for the implementation side.
- Integration role: this is the runtime-facing companion to `ittnotify.h`; it supplies the concrete storage, OS hooks, and weak/dynamic loading mechanisms needed for the stub-pointer API model to work.
- Risks and study notes: recursive mutex init macro contains multiple error-reporting paths and assumes `__itt_report_error` exists elsewhere; many helper macros allocate heap memory and append to raw linked lists, so synchronization must be handled by callers; weakly linked POSIX functions and custom atomics make behavior dependent on toolchain/platform details.
