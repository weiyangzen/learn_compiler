# Research: sources/yasm/modules/objfmts/dbg/Makefile.inc

## Purpose
This Makefile fragment registers the debug object-format implementation for the non-CMake build. It adds the source to the static library sources and enables the module keyword in the build's module list.

## Important APIs/Data Structures
The important variables are `libyasm_a_SOURCES` and `YASM_MODULES`. The fragment appends `modules/objfmts/dbg/dbg-objfmt.c` to the library source list and appends `objfmt_dbg` to enabled modules.

## Control Flow
There is no runtime control flow. At makefile include time, the fragment mutates build variables so the module source is compiled and registered.

## Dependencies
The fragment depends on the parent make system honoring `libyasm_a_SOURCES` and `YASM_MODULES`. Its only source dependency is `dbg-objfmt.c`.

## Integration Points
This file is the Makefile counterpart to the CMake fragment for the debug object format. It connects the runtime `yasm_dbg_LTX_objfmt` module descriptor to builds that use `Makefile.inc` inclusion.

## Risks
Because this file and `CMakeLists.txt` duplicate module registration, one can be updated without the other. A missing `YASM_MODULES` entry would compile the source but leave the module unavailable by keyword.

## Test/Build Signals
The build signal is that `objfmt_dbg` appears in `YASM_MODULES` and `dbg-objfmt.c` is compiled into `libyasm_a`. This fragment does not declare tests.
