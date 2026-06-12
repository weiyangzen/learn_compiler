# Research: sources/valgrind/coregrind/m_mach/dyld_cache.c

## Purpose

`dyld_cache.c` handles Darwin shared dyld cache discovery for macOS 11 and newer. It tells Valgrind about already mapped dyld-cache regions and forwards cached library text segments to the debuginfo layer, avoiding missing symbols and false reports for libraries no longer present as ordinary files.

## Important APIs and Data Structures

- Static `DYLDCache` stores the main cache header pointer, runtime slide, and whether initialization has already been attempted.
- Public APIs are `VG_(dyld_cache_get_slide)`, `VG_(dyld_cache_init)`, `VG_(dyld_cache_might_be_in)`, and `VG_(dyld_cache_load_library)`.
- Helpers `calculate_relative`, `calculate_unslid`, `try_to_init_header`, `try_to_init`, `ensure_init`, `find_image_text`, `output_text_debug_info`, and `output_debug_info` traverse cache metadata.
- The file consumes `dyld_cache_header`, mapping records, subcache records, and image text records from `priv_dyld_internals.h`.

## Control Flow

Initialization calls Darwin `shared_region_check_np` to locate the mapped shared cache, stores the header, computes the slide from the first mapping, validates the cache magic for x86_64/Haswell or arm64/arm64e, and notifies core/tool mmap tracking for each mapping. It also handles optional dynamic data and subcaches, supporting both v1 and v2 subcache entry layouts.

`ensure_init` runs initialization once, emits a warning if it fails, and preloads key libsystem libraries into debuginfo. `VG_(dyld_cache_load_library)` filters out private frameworks, ensures initialization, searches image text metadata for the exact path, validates the Mach-O magic, and calls `VG_(di_notify_dsc)` with the text address and size.

## Dependencies

The file depends on Darwin configuration, debuginfo notification, debug logging, Mach public APIs, syscall execution, libc string/print/file helpers, Darwin syscall numbers, dyld structure definitions, assertions, thread state, and the generic syscall wrapper's mmap notification hook. It also includes Mach-O loader and fat headers.

## Integration Points

The debuginfo subsystem uses `VG_(di_notify_dsc)` results to understand cached dylibs. The syscall/mmap tracking path uses `ML_(notify_core_and_tool_of_mmap)` so the core address-space model and tools see dyld-cache mappings. Tool startup calls `VG_(dyld_cache_init)`, except `drd` is skipped because mapping segments at that stage crashes it.

## Risks

This code is tightly coupled to Apple's evolving private dyld cache format. It uses header-offset checks as feature gates, but incorrect offset/version assumptions can read invalid metadata. `ensure_init` has a noted race if called concurrently. The current library-membership heuristic is path-prefix based and may miss unusual cached paths or over-classify candidates.

## Test and Build Signals

Signals include Darwin 11+ builds on amd64 and arm64, successful detection of the shared cache, mmap notifications for all mappings/subcaches, and debuginfo availability for `/usr/lib/system/libsystem_kernel.dylib`, `libsystem_pthread.dylib`, and `libsystem_platform.dylib`. Runtime logs at debug levels should show cache magic, slide, mappings, and image text records.
