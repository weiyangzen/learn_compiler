# Research: sources/newlib-cygwin/config/gettext.m4

## Purpose

`gettext.m4` provides the top-level GNU gettext Autoconf integration for packages that may use system gettext, an external libintl, or an included `intl/` directory. It decides whether Native Language Support is active, how gettext symbols are provided, and which catalog-building support files are configured.

## Important APIs and Data Structures

- `AM_GNU_GETTEXT([INTLSYMBOL], [NEEDSYMBOL], [INTLDIR])` is the primary macro. It accepts `external`, `no-libtool`, or `use-libtool`, plus optional requirements for `ngettext` or C99 format-string macros.
- `AM_INTL_SUBDIR` gathers prerequisites for building the included `intl` library.
- `AM_GNU_GETTEXT_VERSION` is a compatibility no-op.
- Important variables include `USE_NLS`, `BUILD_INCLUDED_LIBINTL`, `USE_INCLUDED_LIBINTL`, `LIBINTL`, `LTLIBINTL`, `INCINTL`, `POSUB`, `CATOBJEXT`, `INTLLIBS`, `DATADIRNAME`, `INSTOBJEXT`, `GENCAT`, and `INTLOBJS`.
- Cache variables such as `gt_cv_func_gnugettext*_libc` and `gt_cv_func_gnugettext*_libintl` encode which gettext API level was found.

## Control Flow

The macro first validates arguments, requires PO/NLS support, prepares library-prefix and rpath helpers, and optionally primes iconv link flags. If NLS is enabled, it checks for GNU gettext in libc, then in libintl, optionally linking libintl with iconv. If no suitable preinstalled implementation exists and an included `intl` directory is allowed, it switches to the included library and rewrites `LIBINTL`/`LTLIBINTL` to point at the build-tree archive.

`AM_INTL_SUBDIR` then requires compiler, install, type, mmap, iconv, codeset, and locale probes, checks headers/functions needed by gettext runtime code, and finds a sufficiently new `bison` or substitutes `:` when it is unavailable.

## Dependencies

This file depends on other config macros from the same macro set: `AM_PO_SUBDIRS`, `AM_NLS`, `AM_INTL_SUBDIR`, `AM_ICONV_LINKFLAGS_BODY`, `AM_ICONV_LINK`, `AC_LIB_PREPARE_PREFIX`, `AC_LIB_RPATH`, `AC_LIB_LINKFLAGS_BODY`, `AC_LIB_APPENDTOVAR`, `jm_GLIBC21`, `gt_INTDIV0`, `jm_AC_TYPE_UINTMAX_T`, `gt_HEADER_INTTYPES_H`, `gt_INTTYPES_PRI`, `AM_LANGINFO_CODESET`, and `AM_LC_MESSAGES`.

## Integration Points

Configure scripts use `AM_GNU_GETTEXT` to populate Makefile substitutions for `po/`, `intl/`, and link commands. The emitted defines `ENABLE_NLS`, `HAVE_GETTEXT`, and `HAVE_DCGETTEXT` shape C preprocessor paths in translated programs, while `POSUB=po` controls whether the PO directory is processed.

## Risks

The file performs compile/link probes against internal GNU gettext symbols such as `_nl_msg_cat_cntr`, `_nl_domain_bindings`, and `_nl_expand_alias`, so changes can misclassify non-GNU gettext implementations. Ordering with iconv is delicate because gettext may depend on iconv and some projects call `AM_ICONV` separately. Resetting `LIBINTL`, `INCINTL`, or `LIBS` incorrectly can leak unwanted `-lintl` or miss required `-liconv`.

## Test and Build Signals

Useful signals are configure logs reporting whether NLS is used and whether gettext comes from libc, external libintl, or the included `intl` directory. Builds should substitute non-empty `LIBINTL` only when needed, generate `po` catalog rules when NLS is active, and compile gettext runtime prerequisites without missing iconv, inttypes, mmap, locale, or bison fallbacks.
