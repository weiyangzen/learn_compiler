# Research: sources/uclibc-ng/extra/scripts/Makefile.libs.lvl1

## Purpose
This template builds library directories one level below the uClibc source root.

## Important APIs/Data Structures
It sets `top_srcdir=../`, `top_builddir=../`, `includes $(top_builddir)Rules.mak`, `declares all: libs`, `then includes local Makefile.in and top-level Makerules`.

## Control Flow
Make loads global rules/configuration, selects `libs` as the default work target, applies local library rules, and finishes with shared rule definitions.

## Dependencies
It depends on a sibling `Makefile.in` and parent-level `Rules.mak`/`Makerules`.

## Integration Points
`create_makefiles.sh` installs it for directories matched by `*/Makefile.in`, except paths later overwritten by more specific templates.

## Risks
Template misuse at the wrong depth is the main risk. Local `Makefile.in` must provide `libs` prerequisites compatible with shared `Makerules`.

## Test/Build Signals
Running make in a generated one-level library directory should resolve `libs` and include all three makefile fragments cleanly.
