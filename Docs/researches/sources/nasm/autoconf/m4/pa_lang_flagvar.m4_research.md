# Research: sources/nasm/autoconf/m4/pa_lang_flagvar.m4

## Purpose
Maps Autoconf language names to their compiler flag variable names and lists languages with known flag variables.

## Important APIs/data structures
Defines `PA_LANG_FLAGVAR([language])` and `PA_LANG_HAVE_FLAGVAR_LIST`.

## Control flow
Uses `m4_case` to return `CFLAGS`, `CXXFLAGS`, `FFLAGS`, `FCFLAGS`, `ERLCFLAGS`, `OBJCFLAGS`, `OBJCXXFLAGS`, or `GOFLAGS`; unknown languages are fatal.

## Dependencies
Uses Autoconf `_AC_LANG` for default current language.

## Integration points
Used by language-wide flag macros to add accepted options consistently.

## Risks
Adding a new language to configure without updating this map can make flag iteration fail.

## Test/build signals
Autoconf macro expansion should succeed for all languages used by NASM's configure script.
