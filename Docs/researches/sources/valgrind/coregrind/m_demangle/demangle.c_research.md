# Research: sources/valgrind/coregrind/m_demangle/demangle.c

## Purpose
This file is Valgrind's public demangling coordinator. It optionally decodes Valgrind redirect `Z`-encoded symbols, dispatches to language demanglers for C++/Rust/D/Ada-style names, and returns either the demangled name or the original symbol.

## Important APIs/Data Structures
- Public API: `VG_(demangle)(Bool do_cxx_demangling, Bool do_z_demangling, const HChar *orig, const HChar **result)`.
- Public API: `VG_(maybe_Z_demangle)(const HChar *sym, const HChar **so, const HChar **fn, Bool *isWrap, Int *eclassTag, Int *eclassPrio)`.
- Global `Bool VG_(lang_is_ada)` selects Ada demangling behavior.
- Static buffers in `VG_(demangle)` and `VG_(maybe_Z_demangle)` hold the most recent demangled result and decoded redirect soname/function name.

## Control Flow
`VG_(demangle)` first optionally calls `VG_(maybe_Z_demangle)` and, if successful, replaces the input with the decoded function name while discarding the soname. It then checks `do_cxx_demangling`, `VG_(clo_demangle)`, Ada mode, and language prefixes (`_Z`, `_R`, `_D`) before freeing the previous static result and calling `dlang_demangle`, `ada_demangle`, or `ML_(cplus_demangle)`. If demangling fails, it returns the original input.

`VG_(maybe_Z_demangle)` verifies the `_vg[ r/w ][digits]Z[Z/U]_` redirect prefix, rejects inconsistent eclass priority/tag combinations, decodes optional wrapper metadata, protects against the reserved `VG_Z_` soname prefix, then scans the soname and function-name sections. A `ZZ` marker means the function name is Z-escaped; a `ZU` marker means it is copied directly. Invalid escapes report `m_demangle: error Z-demangling` and return `False`.

## Dependencies
- Includes Valgrind core headers for basic types, demangle public declarations, assertions, libc helpers, printing, arena allocation, and command-line options.
- Includes `vg_libciface.h` and `demangle.h` for libiberty demangler interop.
- Calls `VG_(maybe_Z_demangle)`, `VG_(arena_free)`, `VG_(arena_realloc)`, `VG_(strlen)`, `VG_(isdigit)`, and `VG_(message)`.

## Integration Points
- This is the central entry used by stack trace, symbol, and redirect reporting code through `pub_core_demangle.h`.
- Language-specific integration reaches `dlang_demangle`, `ada_demangle`, and `ML_(cplus_demangle)`, with Rust handled by the C++ demangler path because libiberty's cplus dispatcher can call the Rust demangler.
- Z-demangling integrates with Valgrind's redirection/wrapping encoding contract described by the local comments and `pub_core_redir.h`.

## Risks
- Both public functions use static reusable buffers, so returned pointers are invalidated on the next demangling call and the implementation is not reentrant.
- Incorrect Z-escape handling can corrupt wrapper metadata or produce misleading function names.
- `orig[1]` is read after checking `orig != NULL` and `orig[0] == '_'`; this relies on normal nul-terminated symbol strings where reading the second byte is valid.
- Failed demangling intentionally falls back to the original string, which can mask unsupported language encodings unless tests check output.

## Test/Build Signals
- Build signals include successful linkage with all selected language demanglers and Valgrind arena allocation support.
- Behavioral tests should cover plain symbols, `_Z` C++/legacy Rust, `_R` Rust v0, `_D` D, Ada mode, valid redirect names, invalid redirect escapes, wrapper metadata extraction, and static-buffer invalidation expectations.
- Runtime regression signals include stable stack trace names and no `VG_Z_` redirect prefix assertions.
