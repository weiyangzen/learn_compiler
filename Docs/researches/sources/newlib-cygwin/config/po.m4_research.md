# Research: sources/newlib-cygwin/config/po.m4

## Purpose

`po.m4` configures gettext `po/` subdirectories. It finds GNU message tools, derives catalog file lists from `POTFILES.in`, `LINGUAS`, and the user's `LINGUAS` environment, and generates final `po/Makefile` content.

## Important APIs and Data Structures

- `AM_PO_SUBDIRS` is the only macro.
- Tool variables include `MSGFMT`, `GMSGFMT`, `XGETTEXT`, and `MSGMERGE`.
- Generated PO variables include `ALL_LINGUAS`, `POFILES`, `GMOFILES`, `UPDATEPOFILES`, `DUMMYPOFILES`, `CATALOGS`, `POMAKEFILEDEPS`, and `INST_LINGUAS`.
- It captures `OBSOLETE_ALL_LINGUAS` and normalizes unset `LINGUAS` to `%UNSET%`.

## Control Flow

The macro requires make, install, directory-creation, and NLS setup, then searches for GNU-compatible `msgfmt`, `xgettext`, and `msgmerge` using command tests. During output, it scans configured `*/Makefile.in` files, detects PO directories containing `POTFILES.in`, creates `POTFILES`, reads languages from `LINGUAS` or obsolete configure variables, filters install catalogs through the user's `LINGUAS`, substitutes PO file lists into `Makefile.in`, and appends `Rules-*` files while ignoring backup files.

## Dependencies

It depends on `AM_PATH_PROG_WITH_TEST`, `AC_PATH_PROG`, `AM_MKINSTALLDIRS`, `AM_NLS`, shell utilities, gettext command-line tool behavior, and the standard gettext PO directory files `POTFILES.in`, `LINGUAS`, `Makevars`, and `Rules-*`.

## Integration Points

`gettext.m4` requires this macro before deciding whether `POSUB=po`. Generated PO Makefiles drive catalog compilation, updates, dummy targets, and distribution support.

## Risks

Tool detection is based on historical command-line behavior and filters out Solaris/FreeBSD incompatible tools; changes in tool output can misclassify valid programs. The output hook rewrites Makefiles with `sed` and generated lists, so quoting or unusual language names can break substitutions. Obsolete `ALL_LINGUAS` support is preserved and can conflict with `LINGUAS` files.

## Test and Build Signals

Configure should find GNU gettext tools or substitute `:` fallbacks. PO directory output should create `POTFILES` and a Makefile with correct `CATALOGS` after applying `LINGUAS`. `make dist`, `make update-po`, and catalog installation are key validation signals.
