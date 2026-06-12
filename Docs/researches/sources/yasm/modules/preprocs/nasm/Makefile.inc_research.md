# Research: sources/yasm/modules/preprocs/nasm/Makefile.inc

Purpose: Adds NASM preprocessor sources, generator rules for `version.mac`/`nasm-version.c`, host build of `genversion`, module registration, and NASM preprocessor tests.

Important APIs/data structures: This is build metadata rather than runtime C code. Its important structures are Automake/CMake variables, module registrations, test lists, distribution lists, include directives, and generated-file rules.

Control flow: During build-system processing, this file appends sources/tests or includes nested build fragments. The order matters because generated files and sub-suite includes must exist before dependent targets or `TESTS` entries are evaluated.

Dependencies: It depends on the source and fixture paths named inside the file. For generated NASM/GAS preprocessor/parser paths, it also depends on helper generators and expected output files distributed next to the assembly tests.

Integration points: It is the Automake counterpart to the NASM preprocessor CMake file.

Risks: Risks are host-tool build failures, stale generated macros, and source-list skew.

Test/build signals: Key lines observed here include: libyasm_a_SOURCES += modules/preprocs/nasm/nasm-preproc.c; libyasm_a_SOURCES += modules/preprocs/nasm/nasm-pp.h; libyasm_a_SOURCES += modules/preprocs/nasm/nasm-pp.c; libyasm_a_SOURCES += modules/preprocs/nasm/nasm.h; libyasm_a_SOURCES += modules/preprocs/nasm/nasmlib.h; libyasm_a_SOURCES += modules/preprocs/nasm/nasmlib.c.
