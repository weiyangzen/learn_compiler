# Research: sources/yasm/modules/preprocs/Makefile.inc

Purpose: Aggregates Automake inclusion for preprocessor module Makefiles, including cpp, gas, and nasm entries listed in this work item.

Important APIs/data structures: This is build metadata rather than runtime C code. Its important structures are Automake/CMake variables, module registrations, test lists, distribution lists, include directives, and generated-file rules.

Control flow: During build-system processing, this file appends sources/tests or includes nested build fragments. The order matters because generated files and sub-suite includes must exist before dependent targets or `TESTS` entries are evaluated.

Dependencies: It depends on the source and fixture paths named inside the file. For generated NASM/GAS preprocessor/parser paths, it also depends on helper generators and expected output files distributed next to the assembly tests.

Integration points: It also distributes child Makefile includes.

Risks: Risks are build-system skew when child includes change.

Test/build signals: Key lines observed here include: EXTRA_DIST += modules/preprocs/tasm/Makefile.inc; EXTRA_DIST += modules/preprocs/nasm/Makefile.inc; EXTRA_DIST += modules/preprocs/raw/Makefile.inc; EXTRA_DIST += modules/preprocs/cpp/Makefile.inc; EXTRA_DIST += modules/preprocs/gas/Makefile.inc; include modules/preprocs/tasm/Makefile.inc.
