# Research: sources/newlib-cygwin/winsup/cygwin/mm/mmap.cc

## Purpose

`mmap.cc` implements Cygwin's POSIX memory mapping surface on top of Windows section objects, virtual memory APIs, and Cygwin file handlers. It exports `mmap`, `munmap`, `msync`, `mprotect`, `mlock`, `munlock`, `posix_madvise`, and fork repair through `fixup_mmaps_after_fork`. The file also supplies default and specialized `fhandler_base`, `fhandler_dev_zero`, and `fhandler_disk_file` mapping methods so anonymous mappings, `/dev/zero`, disk-file mappings, copy-on-write mappings, noreserve mappings, and mappings beyond EOF can share one bookkeeping model.

## Important APIs and Data Structures

- Public syscall-style APIs: `mmap`, `munmap`, `msync`, `mprotect`, `mlock`, `munlock`, `posix_madvise`, `fixup_mmaps_after_fork`, and `mmap_is_attached_or_noreserve`.
- File-handler APIs: `fhandler_base::mmap/munmap/msync/fixup_mmap_after_fork`, `fhandler_dev_zero::*`, and `fhandler_disk_file::*`.
- `mmap_record` records one mapped region: mapping handle, length, base address, file offset, fd, open flags, POSIX protection, mmap flags, device id, and a variable-length `page_map`.
- `mmap_list` groups records by anonymous mapping or file inode hash and supports record insertion, deletion, and anonymous page reuse.
- `mmap_areas` is the global list-of-lists rooted at `mmapped_areas`.
- `mmap_lock` is an SRW lock guarding the global map lists. Read locks are used for lookups and sync checks; write locks protect map/unmap/protect mutations.
- Helper flag translators `gen_create_protect` and `gen_protect` map POSIX `PROT_*`, `MAP_PRIVATE`, `MAP_ANONYMOUS`, and internal `__PROT_ATTACH` to Windows page protections.

## Control Flow

`mmap` validates offset alignment, protection bits, mapping type, fixed-address alignment, and nonzero length. It rounds the requested address down to Cygwin's allocation granularity when `MAP_FIXED` is absent, resolves the fd through `cygheap_fdget`, treats `/dev/zero` as anonymous, checks file access rights, optionally reopens disk files with execute access, and handles special POSIX-vs-Windows EOF semantics.

Anonymous private mappings are dispatched to `fhandler_dev_zero::mmap`, usually through `VirtualAlloc` or `VirtualAlloc2`; shared anonymous mappings and disk mappings create section objects with `NtCreateSection` and map them with `NtMapViewOfSectionEx` or `NtMapViewOfSection`. On older systems without the extended memory API, address selection is delegated to `mmap_alloc.alloc`.

The main mapping path takes the write lock, finds or creates an `mmap_list`, optionally recycles unused pages in an existing anonymous mapping via `mmap_list::try_map`, calls `mmap_worker`, and records the mapping in `mmap_record`. If a file-backed request extends beyond EOF without `MAP_AUTOGROW`, the valid file-backed prefix is mapped first and the tail is represented as anonymous reserved pages marked with internal `__PROT_ATTACH` so later access can raise `SIGBUS`.

`munmap` validates the address range, scans all records for intersections, updates page maps through `mmap_record::unmap_pages`, and only calls the handler's `munmap` when an entire record has become unused. `msync` finds a record covering every page of the requested range and delegates to the owning handler. `mprotect` applies protections to Cygwin-tracked mappings when present and falls back to raw `VirtualProtect`/`VirtualAlloc` behavior for other process memory.

`fixup_mmaps_after_fork` walks the inherited mapping records in the child, remaps every section at the original address, copies private pages from the parent with `ReadProcessMemory`, preserves page protections, commits noreserve pages when needed, and tolerates failed fixup only for attached beyond-EOF mappings.

## Dependencies

This file depends on Cygwin runtime infrastructure from `winsup.h`, `cygerrno.h`, `path.h`, `fhandler.h`, `dtable.h`, `cygheap.h`, `ntdll.h`, and `mmap_alloc.h`. It uses NT APIs such as `NtCreateSection`, `NtMapViewOfSection`, `NtMapViewOfSectionEx`, `NtUnmapViewOfSection`, `NtLockVirtualMemory`, and `NtUnlockVirtualMemory`; Win32 APIs such as `VirtualAlloc`, `VirtualAlloc2`, `VirtualProtect`, `VirtualFree`, `VirtualQuery`, `FlushViewOfFile`, `FlushFileBuffers`, `PrefetchVirtualMemory`, and `DiscardVirtualMemory`; and Cygwin allocator/list helpers such as `cmalloc`, `ccalloc`, `cfree`, and BSD queue macros.

## Integration Points

- `fhandler_*` classes supply device-specific mapping behavior and are selected from file descriptors or device ids.
- `cygheap->fdtab`, `cygheap_fdget`, and `build_fh_dev` connect memory mappings back to Cygwin descriptor state.
- `mmap_is_attached_or_noreserve` is intended for the exception handler and syscall wrappers that need to retry user-buffer operations after committing noreserve pages or raise `SIGBUS` for attached beyond-EOF pages.
- Fork support depends on child initialization calling `fixup_mmaps_after_fork` with a parent process handle.
- `mmap_alloc` is used only on systems lacking extended memory placement APIs.

## Risks

- EOF handling is delicate because Windows maps files on 4 KiB page behavior while Cygwin reserves 64 KiB allocation slots; the record intersection logic explicitly rounds record length to Windows page size to avoid invalid trailing-slot accesses.
- Fork repair has many failure points: address conflicts, parent memory access failures, copy-on-write protection conversion, and noreserve commit failures can all abort child setup.
- `MAP_NORESERVE` behavior is necessarily approximate because Windows protection changes and decommit/commit behavior do not map directly to POSIX semantics.
- Global bookkeeping must remain synchronized with actual Windows mappings; any missed record deletion or protection update can cause stale access checks or incorrect fork fixup.
- The autoconf `conftest.txt` special case intentionally returns an anonymous map for a specific file-backed test, which is pragmatic but behaviorally surprising.

## Test and Build Signals

- Build-sensitive areas include NT API declarations, `MEM_EXTENDED_PARAMETER` initialization, `fhandler` virtual method signatures, and the packed `mmap_record` layout with variable trailing `page_map`.
- Runtime tests should cover anonymous private/shared mappings, disk mappings, `MAP_FIXED`, `MAP_NORESERVE`, `MAP_PRIVATE` copy-on-write across `fork`, mappings beyond EOF, `MAP_AUTOGROW`, `mprotect`, partial `munmap`, and `msync` on shared disk mappings.
- Error-path tests should verify `EINVAL`, `EACCES`, `ENOMEM`, and `SIGBUS` behavior for invalid offsets, write-protected shared mappings, inaccessible noreserve pages, and beyond-EOF access.
