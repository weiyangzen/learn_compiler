# Research: sources/newlib-cygwin/newlib/libc/ctype/Makefile.inc

## Purpose
This Automake fragment lists ctype and wctype implementation files and their documentation extraction outputs.

## Important APIs/Data Structures
It always adds the core byte ctype files and conditionally adds locale, wide-character, Unicode table, Japanese conversion, and wide transform files when !ELIX_LEVEL_1. It also appends ctype .def files to LIBC_CHEWOUT_FILES and ctype.tex to LIBC_CHAPTERS.

## Control Flow
The control flow is build-time: core ctype_.c and common byte predicates are unconditional; extended functions and wide-character support are gated by EL/IX level; documentation variables are appended after source selection.

## Dependencies
It depends on Automake conditionals, generated documentation tooling from libc/Makefile.inc, and the C sources' generated tables such as categories.t and caseconv.t when wide support is compiled.

## Integration Points
This file integrates the listed ctype C files into libc_a_SOURCES and integrates their documentation with the libc manual chapter pipeline.

## Risks
The source list includes functions beyond this work item, so changes need care not to disturb unresearched files. Missing generated table prerequisites are not expressed here, making stale Unicode tables a maintenance risk.

## Test/Build Signals
Build signals are expected ctype objects in libc_a_SOURCES, generated chewout .def documentation, and ctype.tex appearing in the libc chapter list.
