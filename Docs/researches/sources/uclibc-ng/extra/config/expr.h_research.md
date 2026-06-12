# Research: sources/uclibc-ng/extra/config/expr.h

## Purpose

`sources/uclibc-ng/extra/config/expr.h` is the public data model for Kconfig expressions, symbols, properties, and menus.

## Important APIs and Data Structures

`struct file`, `enum tristate`, `enum expr_type`, `struct expr`, `struct symbol`, `struct property`, `struct menu`, symbol flag constants, iteration macros, and expression function prototypes

## Control Flow

the parser and frontends include this header to allocate symbols/properties/menus, attach dependency expressions, calculate visibility, and traverse all symbols or properties

## Dependencies

depends on `list.h`, `stdio.h`, `stdbool.h` in C mode, and shared symbol globals implemented elsewhere in the Kconfig library

## Integration Points

is the contract between parser, expression evaluator, confdata persistence, and graphical/text frontends

## Risks

ABI-like struct layout changes require coordinated updates across all Kconfig C files; flag reuse can silently change symbol lifecycle behavior

## Test and Build Signals

successful compilation of `conf.o`, `expr.o`, `confdata.o`, `gconf.o`, and parser-generated objects is the primary signal
