# Research: sources/uclibc-ng/Makefile.in

## Purpose

`sources/uclibc-ng/Makefile.in` is the main uClibc build orchestration makefile.

## Important APIs and Data Structures

targets for `all`, `libs`, `headers`, `generated config headers`, `startfiles`, `utilities`, `install steps`, `config frontends`, `clean/distclean`, `and release packaging; variables such as conf`, `mconf`, `nconf`, `HEADERS_RM-*`, and header lists

## Control Flow

includes component makefiles, gates build behavior on `HAVE_DOT_CONFIG`, regenerates config headers from `.config`, creates symlinked/generated headers, builds libraries/startfiles, installs runtime/development artifacts, and dispatches Kconfig modes to `extra/config/conf`

## Dependencies

depends on `Rules.mak`, `many subdirectory Makefile.in files`, `extra/scripts`, `extra/config host tools`, `shell utilities`, `sed`, `tar`, install/link commands, and configuration variables

## Integration Points

ties the Kconfig tools to the library build: `.config` drives generated headers, feature-dependent header pruning, library selection, install layout, and utility builds

## Risks

high blast radius: changing prerequisites or config-header generation can cause stale headers, broken out-of-tree builds, missing install files, or mismatched runtime/development symlinks

## Test and Build Signals

`make menuconfig`, `make oldconfig`, `make headers`, `make all`, `make install_headers`, `make clean`, `and out-of-tree O=` builds are the practical validation signals
