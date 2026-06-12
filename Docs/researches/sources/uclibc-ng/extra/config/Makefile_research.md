# Research: sources/uclibc-ng/extra/config/Makefile

## Purpose

`sources/uclibc-ng/extra/config/Makefile` is the uClibc-local builder for Kconfig host tools.

## Important APIs and Data Structures

`src`, `obj`, `shipped generated sources`, `conf-objs`, `mconf-objs`, `nconf-objs`, `kxgettext-objs`, `hostprogs-y`, and pattern rules for generated and normal objects

## Control Flow

includes shared Kconfig rules, prefixes object paths with the out-of-tree object directory, chooses requested host programs from `MAKECMDGOALS`, compiles objects, links host tools, copies `_shipped` generated sources, and cleans generated state

## Dependencies

depends on `Rules.mak`, `Makerules`, `Makefile.kconfig`, shipped parser/lexer files, host compiler variables, lxdialog, ncurses, and optional GUI dependencies

## Integration Points

is the build bridge used by top-level config targets to produce `extra/config/conf`, `mconf`, `nconf`, `and kxgettext`

## Risks

path-prefixing and generated-source rules are fragile for readonly source trees and `O=` builds; bad host flags break every config frontend

## Test and Build Signals

`make -C extra/config conf`, `make menuconfig`, `make nconfig`, `and make -C extra/config distclean` validate the main paths
