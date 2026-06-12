# Research: sources/newlib-cygwin/include/obstack.h

## Purpose

`obstack.h` exposes the GNU obstack interface: a chunk-backed object stack used to build one growable object at a time, finish it into stable storage, and optionally unwind the stack back to an earlier object. The header is mostly macro API surface, with a small set of implementation functions declared from `obstack.c`.

## Important APIs and Data Structures

- `struct _obstack_chunk` describes an allocated chunk with a `limit`, previous chunk pointer, and inline `contents`.
- `struct obstack` tracks the active chunk, current object base, next free byte, chunk limit, alignment mask, allocation/free callbacks, optional callback argument, and state bits such as `maybe_empty_object`.
- Initialization and allocator selection macros include `obstack_init`, `obstack_begin`, `obstack_specify_allocation`, and `obstack_specify_allocation_with_arg`.
- Growth and allocation macros include `obstack_make_room`, `obstack_grow`, `obstack_grow0`, `obstack_1grow`, `obstack_blank`, `obstack_alloc`, `obstack_copy`, `obstack_copy0`, and fast variants for pre-reserved space.
- Introspection and control macros include `obstack_base`, `obstack_next_free`, `obstack_object_size`, `obstack_room`, `obstack_finish`, `obstack_free`, `obstack_empty_p`, `obstack_chunk_size`, `obstack_alignment_mask`, and `obstack_memory_used`.
- External implementation hooks are `_obstack_begin`, `_obstack_begin_1`, `_obstack_newchunk`, `_obstack_free`, `_obstack_memory_used`, `obstack_alloc_failed_handler`, and `obstack_exit_failure`.

## Control Flow

Callers initialize a `struct obstack` with caller-provided `obstack_chunk_alloc` and `obstack_chunk_free` callbacks or explicit allocation callbacks. Object construction then advances `next_free` while appending bytes, integers, or pointers. If the current chunk lacks room, `_obstack_newchunk` allocates a larger chunk and preserves the in-progress object.

When the object is complete, `obstack_finish` returns the current `object_base`, aligns `next_free`, and starts the next object at the aligned address. `obstack_free` either rewinds within the current chunk directly or delegates to `_obstack_free` to release newer chunks until the target object is reached.

## Dependencies

The header depends on `<stddef.h>` for `size_t` and `ptrdiff_t`, `<string.h>` for `memcpy`, C or C++ linkage support, and external allocator symbols supplied by the includer or passed through the initialization macros. Its public ABI is controlled by `_OBSTACK_INTERFACE_VERSION`, which selects legacy integer sizes or modern `size_t`-based sizes.

## Integration Points

This file integrates with the separate obstack implementation through `_obstack_*` functions while keeping hot operations as macros. It is designed for parsers, assemblers, symbol tables, and other tooling that repeatedly builds variable-length objects such as strings or instruction fragments and then keeps finalized objects stable.

## Risks

Most APIs are macros and may evaluate arguments multiple times outside the GNU C single-evaluation forms, so side effects in arguments are dangerous. Fast growth macros assume enough room already exists. Pointer and integer growth macros assume alignment is suitable for those types. ABI compatibility depends on `_OBSTACK_INTERFACE_VERSION`, and changing struct layout or size typedefs can break binary consumers.

## Test and Build Signals

Useful build signals include successful compilation with GCC and non-GCC preprocessors, C and C++ inclusion, and both obstack interface versions. Runtime signals include stable addresses after `obstack_finish`, correct chunk growth across boundaries, correct unwinding by `obstack_free`, proper handling of zero-length objects, and allocator failure routing through `obstack_alloc_failed_handler`.
