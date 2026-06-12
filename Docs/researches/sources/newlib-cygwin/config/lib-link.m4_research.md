# Research: sources/newlib-cygwin/config/lib-link.m4

## Purpose

`lib-link.m4` implements portable discovery of library link flags, include flags, dependencies, and runtime path options. It is a core helper for gettext-era macros such as iconv and intl detection.

## Important APIs and Data Structures

- `AC_LIB_LINKFLAGS(name [, dependencies])` locates a library and substitutes `LIBNAME` and `LTLIBNAME`.
- `AC_LIB_HAVE_LINKFLAGS(name, dependencies, includes, testcode)` additionally verifies that a library can compile/link requested code and defines `HAVE_LIBNAME`.
- `AC_LIB_RPATH` discovers rpath behavior through `config.rpath`.
- `AC_LIB_LINKFLAGS_BODY` performs breadth-first library/dependency discovery.
- `AC_LIB_APPENDTOVAR(VAR, CONTENTS)` appends include flags without duplicates.
- Key variables include `LIB*`, `LTLIB*`, `INC*`, `HAVE_LIB*`, `rpathdirs`, `ltrpathdirs`, `hardcode_*`, `libext`, and `shlibext`.

## Control Flow

The public macros prepare prefixes and rpath support, then either cache raw link flags or verify the library with a compile/link test. The body macro honors `--with-libNAME-prefix`, searches additional library directories and `LDFLAGS`, detects shared/static archives, builds normal and libtool link flag variants, infers adjacent include directories, and reads `.la` files for dependency libraries. It processes dependencies breadth-first and appends rpath or libtool `-R` options at the end.

## Dependencies

The file depends on `lib-prefix.m4`, `lib-ld.m4`, `config.rpath`, `AC_PROG_CC`, `AC_CANONICAL_HOST`, shell utilities, libtool archive metadata, and compiler/linker conventions for `-L`, `-l`, `-R`, and hardcoded runtime paths.

## Integration Points

`iconv.m4` and `gettext.m4` use these helpers to compute `LIBICONV`, `LIBINTL`, and related include flags. Other configure scripts can reuse it for any library whose flags need to be exported into Makefiles.

## Risks

The `.la` parser sources files directly and trusts `dependency_libs`, so malformed libtool archives can pollute flags. Rpath handling is highly platform-specific and depends on `config.rpath` output. The macro intentionally avoids adding standard `/usr` paths and some `/usr/local` paths under GCC/Linux, which can surprise users expecting explicit flags.

## Test and Build Signals

Configure logs should report how to link each requested library and whether verified libraries exist. Generated Makefiles should contain correct normal and libtool link lines, with no duplicate include flags and no unsupported rpath options.
