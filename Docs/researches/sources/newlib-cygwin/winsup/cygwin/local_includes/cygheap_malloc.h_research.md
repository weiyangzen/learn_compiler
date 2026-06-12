# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/cygheap_malloc.h

## Purpose

`cygheap_malloc.h` declares allocation APIs for memory owned by the Cygwin cygheap rather than the user heap. It also classifies allocation call sites by `cygheap_types` so allocator bookkeeping can distinguish fhandlers, strings, argv buffers, mount data, TLS objects, mmap records, and fork/exec-stage allocations.

## Important APIs and Data Structures

- `enum cygheap_types` names allocation categories such as `HEAP_FHANDLER`, `HEAP_STR`, `HEAP_ARGV`, `HEAP_TLS`, `HEAP_USER`, `HEAP_MMAP`, and staged `HEAP_1_*`/`HEAP_2_*` values.
- `cmalloc()`, `ccalloc()`, `crealloc()`, and `cfree()` are the normal cygheap allocation primitives.
- `cmalloc_abort()`, `ccalloc_abort()`, and `crealloc_abort()` are aborting variants for required allocations.
- `cstrdup()`, `cstrdup1()`, `cwcsdup()`, and `cwcsdup1()` duplicate narrow and wide strings into cygheap storage.
- `cfree_and_set()` frees a `char *` reference and optionally assigns a replacement value.

## Control Flow

Callers choose an allocation category, request cygheap memory through `cmalloc`/`ccalloc`, and later release it through `cfree`. The `*1` string helpers and staged heap categories indicate allocation lifetimes tied to fork/exec phases. Abort variants turn allocation failure into immediate process failure rather than returning `NULL`.

## Dependencies

The header depends on C/C++ linkage, `size_t`, Windows wide-character pointer aliases (`PWCHAR`, `PCWSTR`), and allocator implementation state defined elsewhere in the Cygwin heap manager.

## Integration Points

The declarations are used by core headers such as `cygheap.h` and `devices.h`, where persistent process metadata, duplicated device names, fd handlers, TLS areas, and path strings must live in cygheap-managed memory that survives the right fork/exec boundaries.

## Risks

The selected `cygheap_types` value encodes lifetime and diagnostic intent; using the wrong class can break fork/exec cleanup or make heap debugging misleading. Mixing `cfree` with non-cygheap memory, or freeing cygheap memory through the normal `free`, risks corruption. The aborting APIs are only appropriate where the caller truly cannot recover from allocation failure.

## Test and Build Signals

Build signals include all cygheap consumers resolving the C-linkage allocation functions. Runtime signals include clean fork/exec behavior for fhandlers and strings, no allocator-chain corruption under debug builds, stable wide/narrow string duplication, and correct failure behavior for both nullable and aborting allocation paths.
