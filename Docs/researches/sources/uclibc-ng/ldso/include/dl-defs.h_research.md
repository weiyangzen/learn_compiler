# Research: sources/uclibc-ng/ldso/include/dl-defs.h

## Purpose
Provides dynamic-loader constants and architecture override defaults shared across ldso code.

## Important APIs/Data Structures
Defines cache/library flags (`FLAG_ELF`, `FLAG_ELF_UCLIBC`, `LIB_ELF64)`, `cache file names and formats (header_t`, `libentry_t)`, `load-address abstraction macros (DL_LOADADDR_TYPE`, `DL_RELOC_ADDR`, `DL_INIT_LOADADDR*)`, `function pointer helpers`, `DL_MALLOC_ALIGN`, C symbol prefix handling, and symbol-address matching helpers.

## Control Flow
Configuration gates add preload/cache support and include arch `dl-sysdep.h` under libc builds. Most of the file consists of default macro definitions that architecture headers can override before inclusion.

## Dependencies
Depends on uClibc build macros such as `__LDSO_CACHE_SUPPORT__`, `UCLIBC_RUNTIME_PREFIX`, `_LIBC`, `and arch dl-sysdep.h. Uses ELF types and _dl_munmap` indirectly through macros.

## Integration Points
This is a central portability contract between generic loader code and architecture-specific loaders. It is used by `dl-elf.h`, `ldso.h`, relocation logic, cache handling, and function descriptor targets.

## Risks
Default load-address macros are correct only for scalar load offsets. FDPIC/DSBT and other nonstandard mappings must override consistently with `struct link_map` layout. Cache header changes affect on-disk compatibility.

## Test/Build Signals
Cross-arch builds are the main signal. Runtime loader tests should cover ordinary ELF, cache/preload configurations, and function descriptor architectures if enabled.
