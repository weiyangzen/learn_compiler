# Research: sources/yasm/modules/arch/lc3b/Makefile.inc

## Purpose
Automake registration for LC-3b architecture sources, generated identifier scanner, and tests.

## Important APIs/Data Structures
Adds `lc3barch.c`, `lc3barch.h`, and `lc3bbc.c` to `libyasm_a_SOURCES`, `lc3bid.c` to `nodist_libyasm_a_SOURCES`, and `arch_lc3b` to `YASM_MODULES`.

## Control Flow
Automake builds static sources, generates `lc3bid.c` with `re2c -s`, cleans the generated file, distributes tests and `lc3bid.re`, and includes the LC-3b test fragment.

## Dependencies
Depends on re2c, LC-3b source files, test fragment, and automake variables from the parent build.

## Integration Points
Integrates LC-3b into the automake build and test distribution.

## Risks
Risk is generated scanner not being available before compilation or omitted from clean/dist rules.

## Test/Build Signals
Build signal is successful generation of `lc3bid.c`, module compilation, and LC-3b tests being listed in `TESTS`.
