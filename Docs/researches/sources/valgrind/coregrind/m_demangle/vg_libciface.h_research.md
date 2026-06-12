# Research: sources/valgrind/coregrind/m_demangle/vg_libciface.h

## Purpose
This header adapts GNU libiberty demangler sources to Valgrind's core runtime. It remaps common libc, allocation, assertion, and helper APIs onto Valgrind equivalents so imported demangler files can remain minimally changed.

## Important APIs/Data Structures
- Macro mappings for `abort`, `atoi`, `free`, `memcmp`, `memcpy`, `memmove`, `memset`, `sprintf`, `snprintf`, string functions, and `strtol`.
- Allocation helpers: `xmalloc`, `xmalloc_failed`, `xrealloc`, `xstrdup`, and inline `xmemdup`.
- Type mapping: `#define size_t SizeT`.
- Libiberty allocation macros: `ARRAY_SIZE`, `XNEWVEC`, `XRESIZEVEC`, `XRESIZEVAR`, `XNEW`, `XDELETEVEC`, and `XDUPVEC`.
- Defines `EOF` as `-1` for `safe-ctype`.

## Control Flow
The only executable logic is inline `xmemdup`, which allocates a Valgrind demangle-arena buffer, zero-fills any padding between copied and allocated sizes, copies the source bytes, and returns the duplicate. All other behavior is preprocessor substitution.

## Dependencies
- Includes Valgrind core basics, libc base, assertions, printing, and arena allocation headers.
- All allocation maps to `VG_AR_DEMANGLE`.
- Relies on Valgrind `VG_` libc wrappers for deterministic behavior in coregrind.

## Integration Points
- Included only by libiberty-derived demangler files such as `d-demangle.c`, `rust-demangle.c`, `dyn-string.c`, and `safe-ctype.c`.
- Ensures returned demangled strings are allocated in the same arena managed by `VG_(demangle)`.
- Bridges upstream code that expects `malloc`/`free`/`strlen` style APIs into Valgrind's no-libc core environment.

## Risks
- Macro substitution is broad and can surprise code that expects normal function names or standard signatures.
- `size_t` remapping can conflict if a source already uses system headers or incompatible typedefs.
- Allocation failure behavior is Valgrind-specific and may abort rather than return `NULL`, affecting imported code paths guarded for libiberty's standalone behavior.
- This header must not leak into unrelated Valgrind code because it rewrites common C identifiers.

## Test/Build Signals
- Build signals are successful compilation of imported demangler sources without system libc dependencies.
- Tests should verify that allocated demangled outputs can be freed through Valgrind arena APIs and that standard string/memory operations behave as expected through macros.
- A useful maintenance signal is a clean update of upstream libiberty sources with only this compatibility layer handling most API differences.
