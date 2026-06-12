# Research: sources/valgrind/include/pub_tool_redir.h

## Purpose

`pub_tool_redir.h` defines public macros and constants for Valgrind function replacement and wrapping. It encodes replacement/wrapper intent, soname/function matching, behavioral-equivalence tags, and common platform-specific sonames.

## Important APIs and Data Structures

Core macros include `VG_REPLACE_FUNCTION_EZU`, `VG_REPLACE_FUNCTION_EZZ`, `VG_WRAP_FUNCTION_EZU`, `VG_WRAP_FUNCTION_EZZ`, and convenience `VG_REPLACE_FUNCTION_ZU`, `VG_REPLACE_FUNCTION_ZZ`, `VG_WRAP_FUNCTION_ZU`, `VG_WRAP_FUNCTION_ZZ`. Z-encoded soname constants include libc, libstdc++, libc++, pthread libraries, platform linkers, Darwin dyld, Solaris runtime linker, and libumem names. `SO_SYN_MALLOC` and `SO_SYN_MALLOC_NAME` support soname synonym handling. `VG_(is_soname_ld_so)` checks runtime linker sonames. `VG_WRAP_THREAD_FUNCTION_LIBPTHREAD_ONLY`, `VG_WRAP_THREAD_FUNCTION_LIBC_ONLY`, or `VG_WRAP_THREAD_FUNCTION_LIBC_AND_LIBPTHREAD` is selected by platform.

## Control Flow

There is no local runtime flow besides `VG_(is_soname_ld_so)`. Compile-time macro expansion creates specially named symbols. At library load time, Valgrind's redirection machinery decodes these names, matches sonames and function names, resolves equivalence tags and priorities, and redirects calls to replacements or wrappers.

## Dependencies

It includes `config.h` for Darwin version information and `pub_tool_basics.h` for primitive types. It depends on redirection machinery and symbol-table decoding outside the header.

## Integration Points

Preload libraries such as malloc replacements and thread-tool wrappers use these macros to intercept client shared-library functions. The macros integrate with `valgrind.h` redirection names and with tool preload object naming conventions.

## Risks

Z-encoded names must not contain unencoded underscores in soname sections. Tags must be exactly five decimal digits; `00000` means no behavioral equivalence. Incorrect use of wrap macros for replacement, or replacement macros for wrapping, can break access to original functions. Platform soname drift can cause missed interceptions.

## Test and Build Signals

Signals include preload library symbol inspection, redirection tests for libc/malloc/pthread functions, verbose ambiguity warnings, Darwin version builds, musl/glibc soname coverage, and runtime tests that wrapped functions can call originals when intended.
