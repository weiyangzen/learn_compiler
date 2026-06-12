# Research: sources/newlib-cygwin/config/iconv.m4

## Purpose

`iconv.m4` detects iconv availability, computes link flags for standalone libiconv or in-tree libiconv, and determines the correct `iconv` prototype constness. It supports packages whose gettext or charset conversion code may need iconv from libc, libiconv, or a sibling build tree.

## Important APIs and Data Structures

- `AM_ICONV_LINKFLAGS_BODY` delegates libiconv flag discovery to `AC_LIB_LINKFLAGS_BODY([iconv])`.
- `AM_ICONV_LINK` tests for usable `iconv_open`, `iconv`, and `iconv_close`.
- `AM_ICONV` adds declaration probing for `ICONV_CONST`.
- Variables include `LIBICONV`, `LTLIBICONV`, `INCICONV`, `am_cv_func_iconv`, `am_cv_lib_iconv`, and `am_cv_proto_iconv`.
- Defines include `HAVE_ICONV` and `ICONV_CONST`.

## Control Flow

The link macro first tries iconv with include flags only, which catches libc implementations and user-specified include paths. If that fails and `../libiconv` exists, it tries in-tree static archive locations. If still unresolved, it links with discovered `LIBICONV`. Successful standalone-library detection appends `INCICONV` to `CPPFLAGS` and reports link flags. `AM_ICONV` then compiles a declaration test to decide whether the input buffer parameter is `char **` or `const char **`.

## Dependencies

The file depends on `lib-prefix.m4` and `lib-link.m4` helpers, the C compiler, `<stdlib.h>`, `<iconv.h>`, and the optional sibling `../libiconv` build directory.

## Integration Points

`gettext.m4` invokes iconv discovery because libintl may require libiconv. Generated Makefiles consume `LIBICONV` and `LTLIBICONV`, while C sources use `HAVE_ICONV` and `ICONV_CONST` to compile portable calls.

## Risks

The in-tree libiconv archive path assumes specific `.libs` or `_libs` build directories. The fallback link branch temporarily assigns `CPPFLAGS="$LIBS $INCICONV"`, which is historically intentional but easy to break if edited. Incorrect `ICONV_CONST` detection causes prototype mismatches or warnings promoted to errors.

## Test and Build Signals

Configure should report whether iconv exists and, when applicable, how to link libiconv. C code using `ICONV_CONST` should compile without conflicting declarations across libc iconv, GNU libiconv, and in-tree libiconv builds.
