# Research: sources/make/src/makeint.h

## Purpose

`makeint.h` is GNU Make's internal umbrella header. It centralizes configuration, portability fixes, common system headers, OS identification, gettext support, parser character classes, global declarations, public internal helper prototypes, feature constants, and cross-module global variables. Almost every implementation file includes it first, so it defines the shared compilation contract for the program.

## Important APIs/Data Structures

- OS macros such as `MK_OS_HURD`, `MK_OS_CYGWIN`, `MK_OS_ZOS`, `MK_OS_OS2`, and `MK_OS_VMS` normalize platform detection.
- Portability macros include `free_alloca()`, `ATTRIBUTE()`, `UNUSED`, `NORETURN`, `PATH_VAR()`, `GET_PATH_MAX`, integer min/max helpers, `S_ISREG`, `S_ISDIR`, `EINTRLOOP()`, and `ENULLLOOP()`.
- String and bit helpers include `streq()`, `strneq()`, `patheq()`, `ANY_SET()`, `NONE_SET()`, `ALL_SET()`, `ARRAYLEN()`, `CSTRLEN()`, `STRING_SIZE_TUPLE()`, and `INTSTR_LENGTH`.
- Parser maps define `MAP_NUL`, `MAP_BLANK`, `MAP_NEWLINE`, `MAP_COMMENT`, `MAP_SEMI`, `MAP_EQUALS`, `MAP_COLON`, `MAP_VARSEP`, `MAP_PIPE`, `MAP_DOT`, `MAP_COMMA`, `MAP_USERFUNC`, `MAP_VARIABLE`, `MAP_DIRSEP`, `MAP_SPACE`, and `MAP_PATHSEP`.
- `floc` records file/line/offset source locations for diagnostics.
- Diagnostic and formatting APIs include `message()`, `error()`, `fatal()`, `format()`, `perror_with_name()`, `pfatal_with_name()`, and wrapper macros `O`, `OS`, `OSS`, `OSSS`, `ON`, `ONN`, `OSN`, `ONS`.
- Utility APIs declared here include `make_toui()`, integer-to-string helpers, random seed/generator, allocation wrappers, token scanning, continuation collapse, dependency copy/free support through other headers, temporary-file APIs, and reliable read/write helpers.
- Global declarations expose make's core state: option flags, output-sync mode constants, environment names, jobserver auth, job slots, load average, `program`, `starting_directory`, `makelevel`, version/build strings, `stopchar_map`, and platform-specific VMS/Windows state.

## Control Flow

This header is consumed before most other local headers. It first imports `config.h` and `gnumake.h`, then establishes compile-time compatibility settings before standard headers are included. It conditionally supplies missing platform declarations and macro fallbacks, then defines common parser and path behavior used by source readers and scanners.

The runtime control flow implied by this file is indirect: `main.c` initializes `stopchar_map`, and then parsing helpers throughout the codebase use `STOP_SET()`, `ISBLANK()`, `ISSPACE()`, `END_OF_TOKEN()`, `NEXT_TOKEN()`, and `ISDIRSEP()` instead of raw `ctype`/path checks. Error paths use the declared diagnostics and length-estimating wrapper macros to allocate formatted buffers. System calls that may return `EINTR` are expected to use `EINTRLOOP()`/`ENULLLOOP()`.

## Dependencies

`makeint.h` depends on generated `config.h`, local public `gnumake.h`, standard C/POSIX headers, optional VMS/Windows/OS2 headers, gettext, glob, and many configure feature macros. It declares interfaces implemented in files including `misc.c`, `output.c`, `main.c`, directory/file/rule/variable modules, archive support, string cache, Guile/load modules, remote job modules, and platform-specific VMS code.

## Integration Points

- `mkcustom.h` is included at the end of `config.h`, before `makeint.h` completes its setup, so configure-level feature macros directly affect this header.
- `main.c` defines and initializes many globals declared here, especially command flags and `stopchar_map`.
- `misc.c` implements most generic helpers declared here.
- `output.c` implements diagnostics declared here and relies on `program`, `makelevel`, and output-sync globals from this contract.
- `posixos.c` implements OS services declared separately in `os.h` but uses portability macros and helper declarations from this header.
- Parser, variable, function, dependency, directory, archive, and job modules depend on the stop-character map and allocation/diagnostic APIs declared here.

## Risks

- Because this header is included broadly, small changes can affect gnulib imports, platform builds, and unrelated subsystems.
- Several macros evaluate arguments more than once or depend on global `stopchar_map`; misuse before initialization can misparse input.
- Conditional declarations can conflict with system headers on unusual platforms if configure probes are wrong.
- Global-variable declarations make cross-module coupling easy; changing semantics of a flag or helper can silently alter many files.
- The `EINTRLOOP()` macro is useful but does not cover every system call or every partial I/O case; callers still need operation-specific handling.

## Test/Build Signals

- Full builds across representative POSIX, Windows, VMS, DOS/OS2, Cygwin/Hurd, and z/OS configurations are the strongest signal for this file.
- Parser tests indirectly validate `stopchar_map` classification for whitespace, path separators, variables, comments, and separators.
- Diagnostics tests validate formatting through `floc` and `O`/`OS` wrappers.
- Configure-matrix builds should toggle missing libc functions, output sync, jobserver, archive, Guile/load support, and maintainer mode.
