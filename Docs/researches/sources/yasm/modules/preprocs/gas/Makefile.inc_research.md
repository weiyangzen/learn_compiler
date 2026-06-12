# Research: sources/yasm/modules/preprocs/gas/Makefile.inc

Purpose: Adds GAS preprocessor implementation/evaluator files to Automake and includes GAS preprocessor tests.

Important APIs/data structures: This is build metadata rather than runtime C code. Its important structures are Automake/CMake variables, module registrations, test lists, distribution lists, include directives, and generated-file rules.

Control flow: During build-system processing, this file appends sources/tests or includes nested build fragments. The order matters because generated files and sub-suite includes must exist before dependent targets or `TESTS` entries are evaluated.

Dependencies: It depends on the source and fixture paths named inside the file. For generated NASM/GAS preprocessor/parser paths, it also depends on helper generators and expected output files distributed next to the assembly tests.

Integration points: It contributes `preproc_gas` to module registration and distribution.

Risks: Risks are stale test include or source list drift.

Test/build signals: Key lines observed here include: libyasm_a_SOURCES += modules/preprocs/gas/gas-preproc.c; libyasm_a_SOURCES += modules/preprocs/gas/gas-eval.h; libyasm_a_SOURCES += modules/preprocs/gas/gas-eval.c; YASM_MODULES += preproc_gas; EXTRA_DIST += modules/preprocs/gas/tests/Makefile.inc; include modules/preprocs/gas/tests/Makefile.inc.
