# Research: sources/newlib-cygwin/winsup/cygwin/mm/heap.cc

## Purpose
`heap.cc` manages the user-visible Cygwin process heap backing `sbrk()`. It reserves an initial virtual-memory region, commits/decommits pages as the program break moves, and extends the heap reservation in chunks when needed.

## Important APIs/Data Structures
- `user_heap_info::init()` initializes heap reservation and committed state.
- `extern "C" void *sbrk(ptrdiff_t n)` forwards to `cygheap->user_heap.sbrk(n)`.
- `user_heap_info::sbrk(ptrdiff_t n)` implements program-break movement.
- `eval_initial_heap_size()` reads the PE optional-header `LoaderFlags` field to choose the initial heap size in MiB.
- `base`, `ptr`, `top`, `max`, and `chunk` track reserved base, logical break, committed top, reservation end, and chunk size.

## Control Flow
Initialization reads the desired initial heap size, defaulting to 512 MiB and clamping to 4 through 8,388,608 MiB. For a fresh process, it tries to reserve at `USERHEAP_START`; if that fails, it scans virtual memory for a suitable free region, remembers the largest free range, and falls back to the largest acceptable region or a minimum heap. For a forked child with an existing base, it reserves the same address range as the parent and commits the already-used portion, aborting if the mapped address differs.

`sbrk(0)` returns the current break. Positive movement rounds the new break to a page boundary, commits pages within the current reservation when possible, or reserves another region at `max` and commits across the old and new regions. Negative movement rounds downward and decommits pages with `VirtualFree(MEM_DECOMMIT)`. On success it updates `ptr` and `top` and returns the old break; on failure it sets `ENOMEM` and returns `(void *) -1`.

## Dependencies
- `winsup.h`, `cygerrno.h`, `shared_info.h`, `path.h`, `fhandler.h`, `dtable.h`, `cygheap.h`, `child_info.h`, `ntdll.h`, and `memory_layout.h`.
- Windows memory APIs `VirtualAlloc`, `VirtualQuery`, and `VirtualFree`.
- PE header structures from the Windows API for reading `LoaderFlags`.
- Fork state through `__in_forkee` and `fork_info`.
- `wincap` supplies page size and allocation granularity.

## Integration Points
- Exposes the traditional `sbrk()` interface to newlib malloc or compatibility users.
- Stores heap metadata in `cygheap->user_heap`, linking this user heap to the internal cygheap initialization path.
- Forked children rely on this file to recreate the parent's heap mapping at the same virtual address.
- Debug tracing reports heap base, top, and size early in startup.

## Risks
- The file notes that `sbrk()` no longer handles split heaps, while extension logic still reserves subsequent chunks at `max`.
- Shrinking across virtual-memory reservation borders is marked as a FIXME and may require multiple `VirtualFree` calls.
- Initial heap size overloads an obsolete PE field, so toolchain changes could affect configuration.
- Address-space fragmentation can force smaller fallback heaps or fatal startup errors.
- Reservation and commit are separate Windows operations; partial failure paths must avoid leaving unknown reserved regions.

## Test/Build Signals
- Startup tests should verify default, minimum, maximum, and PE-configured heap sizes.
- Fork tests should confirm same-address reservation and committed-size restoration.
- `sbrk()` tests should cover zero, small positive increments within a page, page-crossing increments, large extensions, shrink, and failure paths.
- Memory diagnostics should confirm debug logs report realistic heap base/top/size.
