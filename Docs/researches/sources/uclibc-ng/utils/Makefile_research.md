# Research: sources/uclibc-ng/utils/Makefile

## Purpose
Top-level make entry for uClibc utility programs.

## Important APIs/Data Structures
- Sets parent source/build directories.
- Includes `Rules.mak`, local `Makefile.in`, and `Makerules`.
- Defines `all: utils`.

## Control Flow
Make loads global build settings, then `utils/Makefile.in` defines utility targets, host utility targets, install rules, and cleaning.

## Dependencies
Depends on the parent uClibc build system and `utils/Makefile.in`.

## Integration Points
Supports subdirectory builds of tools such as `getconf`, `ldd`, `ldconfig`, `iconv`, `msgfmt`, and `msgmerge`.

## Risks
Relative path assumptions must match subdirectory invocation. All feature gating is delegated to `Makefile.in`.

## Test/Build Signals
`make -C utils` should build the same configured utilities as the top-level `make utils` target.
