# Research: sources/uclibc-ng/extra/config/conf.c

## Purpose

`sources/uclibc-ng/extra/config/conf.c` is the line-oriented Kconfig configuration frontend.

## Important APIs and Data Structures

`enum input_mode`, `global prompt state`, `conf_askvalue`, `conf_string`, `conf_sym`, `conf_choice`, `recursive conf`, `check_conf`, `conf_usage`, `main`, `and xfgets`

## Control Flow

`main` parses mode flags, reads Kconfig and existing config state, applies defconfig/all*config/randconfig/list modes or recursively prompts visible menus, validates unresolved symbols with `check_conf`, then writes `.config` and autoconf output as needed

## Dependencies

depends on `lkc.h`, symbol/menu APIs, confdata read/write APIs, locale/gettext, standard I/O, terminal availability, random seeding, and filesystem stat calls

## Integration Points

implements the `conf binary used by top-level config`, `oldconfig`, `silentoldconfig`, `defconfig`, `randconfig`, and related make targets

## Risks

prompt logic and mode handling are easy to regress: a missed visibility check can ask hidden questions, while write-order mistakes can leave stale generated headers

## Test and Build Signals

`make oldconfig`, `make silentoldconfig`, `make allnoconfig`, `make randconfig`, `make listnewconfig`, `and direct extra/config/conf --help`/mode invocations are useful signals
