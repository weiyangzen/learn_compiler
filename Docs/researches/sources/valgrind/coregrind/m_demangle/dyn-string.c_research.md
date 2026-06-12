# Research: sources/valgrind/coregrind/m_demangle/dyn-string.c

## Purpose
This file implements libiberty's growable nul-terminated string abstraction for demangler support code. It provides allocation, resizing, insertion, appending, copying, substring, release, and equality operations using Valgrind's demangle arena through `vg_libciface.h`.

## Important APIs/Data Structures
- Public functions mirror `dyn-string.h`: `dyn_string_init`, `dyn_string_new`, `dyn_string_delete`, `dyn_string_release`, `dyn_string_resize`, `dyn_string_clear`, copy/prepend/insert/append variants, `dyn_string_substring`, and `dyn_string_eq`.
- `dyn_string_t` points to `struct dyn_string` containing `allocated`, `length`, and `char *s`.
- String contents are always maintained as nul-terminated byte strings.

## Control Flow
Initialization allocates an internal buffer and sets length to zero. Most mutation functions first ensure capacity with `dyn_string_resize`, then use `memcpy`, `memmove`, or direct byte assignment to change the buffer and update `length`. Insert/prepend operations shift existing content before copying new content. Append operations are thin wrappers over insert-at-end. `dyn_string_release` transfers ownership of the underlying character buffer and frees the container struct, while `dyn_string_delete` frees both.

## Dependencies
- Includes `vg_libciface.h` before `dyn-string.h`, mapping allocation and libc calls to Valgrind's arena and libc wrappers.
- Uses `strlen`, `strcmp`, `memcpy`, and `memmove` through compatibility macros.
- Some allocation-failure paths are guarded by `RETURN_ON_ALLOCATION_FAILURE`, but Valgrind's mapped allocation normally aborts on failure.

## Integration Points
- Used by libiberty-derived demangler code that expects GCC's `dyn-string` API.
- The header macros `dyn_string_length`, `dyn_string_buf`, and `dyn_string_compare` depend on the fields maintained here.
- All allocations belong to `VG_AR_DEMANGLE`, aligning ownership with `VG_(demangle)` cleanup behavior.

## Risks
- The API uses signed `int` lengths and capacities; extremely large inputs can overflow or mis-size buffers.
- Many functions assume valid positions and non-null inputs from callers, so parser bugs can become memory bugs.
- `dyn_string_release` changes ownership semantics and can leak if callers forget that the container has been freed but the buffer remains live.
- Divergence from upstream libiberty behavior could affect demangler code that relies on exact resizing or failure semantics.

## Test/Build Signals
- Build signals are successful compilation with the Valgrind macro-mapped libc interface.
- Unit-style checks should cover init/delete, append/prepend/insert at beginning/middle/end, char insertion, substring extraction, release ownership, equality, and resizing across capacity boundaries.
- Demangler integration tests should include long names that force repeated growth.
