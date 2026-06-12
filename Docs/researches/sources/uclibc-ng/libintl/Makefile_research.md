# Research: sources/uclibc-ng/libintl/Makefile

## Purpose
Top-level build wrapper for the libintl directory. It connects local libintl declarations to global uClibc build rules.

## Important APIs/Data Structures
Sets `top_srcdir`, `top_builddir`, includes `Rules.mak`, declares `all: libs`, includes `Makefile.in`, and includes global `Makerules`.

## Control Flow
Make reads global configuration, exposes `libs` as the default target, pulls in libintl-specific object variables from `Makefile.in`, then lets `Makerules` build archive/shared library targets.

## Dependencies
Depends on repository-level `Rules.mak`, `Makerules`, and the adjacent `Makefile.in`.

## Integration Points
The file is the directory entry point; source selection and feature gating are intentionally delegated to `Makefile.in`.

## Risks
Path assumptions are fixed to one level below the top source/build directory. Adding logic here instead of `Makefile.in` can diverge from sibling library conventions.

## Test/Build Signals
Build signal is invoking make in `libintl/` and seeing global `libs` consume `libintl-a-y` and `libintl-so-y` from `Makefile.in`.
