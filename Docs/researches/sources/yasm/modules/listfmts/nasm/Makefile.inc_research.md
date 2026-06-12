# Research: sources/yasm/modules/listfmts/nasm/Makefile.inc

## Purpose
This Automake include adds the NASM-style listing-format implementation to the library and module list.

## Important APIs/Data Structures
It appends `modules/listfmts/nasm/nasm-listfmt.c` to `libyasm_a_SOURCES` and `listfmt_nasm` to `YASM_MODULES`. Commented lines show a placeholder for future list-format tests.

## Control Flow
The parent listfmts makefile includes this file, after which Automake compiles the implementation and registers the module.

## Dependencies
It depends on the parent build variables and the source file exporting the expected `yasm_nasm_LTX_listfmt` symbol.

## Integration Points
It is the Automake bridge between the NASM listing implementation and Yasm module discovery.

## Risks
The commented-out tests mean this module may be built without direct listing regression coverage in this subtree.

## Test/Build Signals
Build success includes `nasm-listfmt.c` in `libyasm.a` and lists `listfmt_nasm` in module metadata.
