# Research: sources/uclibc-ng/ldso/Makefile

## Purpose
Top-level make entry for the uClibc-ng dynamic loader subtree.

## Important APIs/Data Structures
Defines `top_srcdir`, `top_builddir`, `and the default target all: libs. Includes the common rule files and local Makefile.in`.

## Control Flow
Make evaluation sets relative root paths, includes `Rules.mak`, aliases `all` to `libs`, includes dynamic-loader sub-make fragments, then includes `Makerules`.

## Dependencies
Depends on `../Rules.mak`, `Makefile.in`, `and ../Makerules`.

## Integration Points
Connects the ldso subtree to the repository-wide uClibc build system. It delegates actual object/library definitions to `ldso/Makefile.in`.

## Risks
Relative path assumptions are critical; moving the file without adjusting `top_srcdir`/`top_builddir` breaks includes. The file itself has no arch conditionals, so all behavior is delegated.

## Test/Build Signals
`make -C sources/uclibc-ng/ldso` or the full uClibc build should reach the `libs` target and include both ldso and libdl fragments.
