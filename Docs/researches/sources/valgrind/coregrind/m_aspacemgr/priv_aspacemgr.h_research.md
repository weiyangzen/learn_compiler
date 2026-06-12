# Research: sources/valgrind/coregrind/m_aspacemgr/priv_aspacemgr.h

## Purpose
This private header defines the internal contract for Valgrind's address-space manager. It centralizes the minimal imports, local assertion support, syscall wrappers, and segment-name APIs used by the `m_aspacemgr` implementation files.

## Important APIs and Data Structures
- `aspacem_assert(expr)` routes failed internal invariants to `ML_(am_assert_fail)` without depending on the normal assertion module graph.
- Fatal helpers include `ML_(am_exit)`, `ML_(am_barf)`, and `ML_(am_barf_toolow)`.
- Low-level wrappers include `ML_(am_open)`, `ML_(am_close)`, `ML_(am_read)`, `ML_(am_readlink)`, `ML_(am_fcntl)`, `ML_(am_lseek)`, mmap/munmap/mremap helpers, and file metadata resolution helpers.
- Segment-name APIs from `aspacemgr-segnames.c` are declared here, including allocation, refcounting, validation, lookup, and debug display.

## Control Flow
- This header does not own runtime control flow, but it shapes the call graph by allowing address-space manager files to call local low-level helpers without importing high-level core modules.
- Platform-specific includes add Darwin Mach support, Linux file/malloc helpers, and FreeBSD process helpers only when required.
- The declarations split responsibilities between common address-space manager support, platform-specific sanity checks, and segment-name storage.

## Dependencies
- Imports core basics, syscall numbers, VKI types, debug logging, libc base helpers, syscall helpers, and options.
- Includes the public address-space manager header as the self-facing public contract.
- Conditional dependencies are guarded by `VGO_freebsd`, `VGO_darwin`, and `VGO_linux`.

## Integration Points
- All private `m_aspacemgr` implementation units include this header to share internal helpers.
- It is the bridge between the public `pub_core_aspacemgr.h` API and private implementation details.
- The segment-name declarations connect general address-space segment management to `aspacemgr-segnames.c`.

## Risks
- Because the address-space manager is foundational, adding dependencies here can introduce circular module dependencies.
- The custom assert and syscall wrappers bypass normal higher-level facilities by design; incorrect use can reduce diagnostic consistency.
- Platform guards must stay synchronized with the implementation files that define these declarations.

## Test and Build Signals
- A clean build across Linux, Darwin, FreeBSD, and Solaris-like configurations is the main signal for include and prototype correctness.
- Address-space manager sanity checks validate that the low-level wrappers and `aspacem_assert` paths are usable before the rest of the core is fully initialized.
- Segment-name build failures here usually indicate mismatches with `aspacemgr-segnames.c`.
