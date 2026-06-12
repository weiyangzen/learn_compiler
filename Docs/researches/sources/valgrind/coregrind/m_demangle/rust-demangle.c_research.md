# Research: sources/valgrind/coregrind/m_demangle/rust-demangle.c

## Purpose
This file implements Rust symbol demangling for both legacy `_ZN...E` symbols and Rust v0 `_R...` symbols. It supports callback-based output and allocated string output, handling Rust paths, generics, types, lifetimes, trait objects, const generics, punycode identifiers, and optional verbose hash printing.

## Important APIs/Data Structures
- Public APIs: `rust_demangle_callback(const char *mangled, int options, demangle_callbackref callback, void *opaque)` and `rust_demangle(const char *mangled, int options)`.
- `struct rust_demangler` stores the symbol span, callback, parse cursor, error flag, print suppression flag, verbosity, mangling version, recursion counter, and bound lifetime depth.
- `struct rust_mangled_ident` stores an identifier's ASCII and optional punycode sections.
- `struct str_buf` is the allocated-output adapter used by `rust_demangle`.
- Core parser/printer functions include `parse_integer_62`, `parse_ident`, `print_ident`, `demangle_path`, `demangle_type`, `demangle_generic_arg`, `demangle_dyn_trait`, and `demangle_const`.

## Control Flow
`rust_demangle_callback` initializes parser state, detects v0 (`_R`) or legacy (`_ZN`) format, validates allowed characters, and dispatches to format-specific handling. Legacy handling strips a suffix, verifies a terminal hash-like path segment, optionally hides that hash unless `DMGL_VERBOSE` is set, then prints path components separated by `::`. v0 handling calls `demangle_path`, optionally parses and suppresses the instantiating crate, and requires the cursor to end exactly at the symbol length. Recursive parsing uses explicit depth accounting unless `DMGL_NO_RECURSE_LIMIT` is supplied. `rust_demangle` wraps the callback API with a growable buffer and appends a nul terminator on success.

## Dependencies
- Includes `vg_libciface.h`, `ansidecl.h`, `demangle.h`, and `safe-ctype.h`.
- Uses Valgrind-mapped `strlen`, `strncmp`, `memcpy`, `memset`, `snprintf`, `xrealloc`, and `free`.
- Uses safe ctype macros for deterministic ASCII classification.

## Integration Points
- Declared in `demangle.h`.
- Reached from the libiberty C++ demangler dispatch for Rust-style names and indirectly from `VG_(demangle)` for `_Z` legacy and `_R` v0 symbols.
- Shares option bits such as `DMGL_VERBOSE` and `DMGL_NO_RECURSE_LIMIT` with the other demanglers.

## Risks
- Rust v0 grammar is complex and recursive; incorrect cursor restoration for back references can corrupt parse state.
- `DMGL_NO_RECURSE_LIMIT` removes the guard against stack exhaustion on crafted input.
- Punycode and escape decoding are security-sensitive because they transform byte sequences into output identifiers.
- Legacy Rust filtering intentionally resembles C++ `_ZN` names; false positives or false negatives affect stack trace readability.

## Test/Build Signals
- Build signals are successful compilation with `safe-ctype.c` tables and the Valgrind libc compatibility macros.
- Tests should cover legacy symbols with and without verbose hashes, v0 crate/path/generic names, trait objects with associated type bindings, lifetimes, function pointer types, const generics, invalid characters, suffix stripping, and recursion-limit failures.
- Integration regression tests should verify that C++ `_ZN` symbols not matching Rust hash rules are not consumed as Rust.
