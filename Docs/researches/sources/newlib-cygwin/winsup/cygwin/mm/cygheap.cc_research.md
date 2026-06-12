# Research: sources/newlib-cygwin/winsup/cygwin/mm/cygheap.cc

## Purpose
`cygheap.cc` manages Cygwin's internal heap and related process-global state. It initializes the cygheap region, implements small bucketed allocation helpers used by runtime metadata, repairs heap state across fork/exec, derives installation identity, stores root/user information, and tracks thread TLS records for signal/profiling code.

## Important APIs/Data Structures
- Global `init_cygheap *cygheap` starts as `cygheap_dummy` and later points at the reserved Cygwin heap.
- `cygheap_max` tracks the high-water mark of committed cygheap use.
- `cygheap_entry` prepends a type tag to public cygheap allocations.
- `_cmalloc_entry`, `bucket_val[]`, and `cygheap->buckets[]` implement size-bucket allocation.
- Public allocation helpers include `cmalloc`, `cmalloc_abort`, `crealloc`, `crealloc_abort`, `ccalloc`, `ccalloc_abort`, `cfree`, `cstrdup`, `cstrdup1`, `cwcsdup`, and `cwcsdup1`.
- `tls_sentry`, `threadlist_t`, and `nthreads` coordinate TLS list access.
- `cygheap_fixup_in_child()`, `cygheap_init()`, and `setup_cygheap()` are major lifecycle entry points.

## Control Flow
Startup begins with a dummy cygheap containing default UTF-8 conversion. `cygheap_init()` reserves and commits the fixed cygheap address range, initializes defaults, file descriptor table, signal data, and the TLS list. `setup_cygheap()` then initializes user data, installation root/key information, and process group data. `_csbrk()` advances `cygheap_max` and commits pages as needed. `_cmalloc()` selects a bucket from `bucket_val[]`, reuses a free-list block or grows via `_csbrk()`, and links new blocks into the allocation chain. Public allocation wrappers add `cygheap_entry` type metadata and handle abort-on-failure variants.

During fork or spawn, `cygheap_fixup_in_child()` reserves/commits the child cygheap at the expected address, copies parent content, reinitializes local structures, clears selected exec-sensitive fields, and scans allocation metadata to free or retag entries based on heap lifetime type. Installation root initialization normalizes the Cygwin DLL path, computes a hash key, strips `bin`, and writes installation information to registry keys. TLS functions grow the thread list in chunks, create per-thread mutexes, remove entries while returning a locked mutex to the caller, find signal-delivery candidates, compute the global blocked-signal mask, and expose non-main thread handles for profiling.

## Dependencies
- Cygwin headers include `winsup.h`, `cygerrno.h`, `security.h`, `path.h`, `tty.h`, `fhandler.h`, `dtable.h`, `cygheap.h`, `child_info.h`, `heap.h`, `sigproc.h`, `pinfo.h`, `registry.h`, `ntdll.h`, and `memory_layout.h`.
- Windows APIs include `VirtualAlloc`, `VirtualQuery`, `CreateFileW`, `GetFinalPathNameByHandleW`, `CloseHandle`, mutex APIs, and registry-related NT helpers.
- Runtime globals such as `child_proc_info`, `spawn_info`, `dynamically_loaded`, `cygwin_hmodule`, `wincap`, and `pid` are used directly.
- Signal and TLS integration depends on `_cygtls`, `sigset_t`, and `sigismember`.

## Integration Points
- Provides allocation storage for many Cygwin runtime objects that must survive outside the normal user heap.
- Fork/exec startup depends on cygheap being mapped at fixed addresses and copied from the parent.
- Installation keys isolate shared object names across separate Cygwin installations.
- User, mount-root, fd table, process group, signal, and TLS subsystems store state in this heap.
- Profiling uses `cygheap_profthr_all()` to sample non-main thread PCs.

## Risks
- Fixed-address reservation and copying are fragile under address-space pressure or layout changes.
- Allocation type tags control fork/exec cleanup; wrong tags can leak state into children or free live data.
- Bucket arithmetic uses low-level bit operations and assumes sizes fit the configured bucket range.
- TLS list functions intentionally return with per-thread mutexes locked; callers must unlock correctly.
- Installation path normalization handles drive, long-path, and UNC forms, making edge paths risky.
- `ccalloc()` multiplies `n * size` without visible overflow checking.

## Test/Build Signals
- Fork, spawn, and exec tests should verify cygheap copy, cleanup, hook reset, and user heap reset behavior.
- Allocation tests should cover every bucket boundary, realloc growth, free-list reuse, abort variants, and string duplication helpers.
- Path tests should cover drive-letter, long-prefix, UNC, and root-directory Cygwin DLL locations.
- Thread/signal tests should exercise add/remove/find TLS, signal-wait preference, blocked-mask computation, and mutex handoff.
- Profiling builds should verify `cygheap_profthr_all()` sees non-main thread handles.
