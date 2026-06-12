# Research: sources/yasm/modules/preprocs/cpp/Makefile.inc

Purpose: Adds `cpp-preproc.c` to Automake libyasm sources for the CPP preprocessor module.

Important APIs/data structures: This is build metadata rather than runtime C code. Its important structures are Automake/CMake variables, module registrations, test lists, distribution lists, include directives, and generated-file rules.

Control flow: During build-system processing, this file appends sources/tests or includes nested build fragments. The order matters because generated files and sub-suite includes must exist before dependent targets or `TESTS` entries are evaluated.

Dependencies: It depends on the source and fixture paths named inside the file. For generated NASM/GAS preprocessor/parser paths, it also depends on helper generators and expected output files distributed next to the assembly tests.

Integration points: It is included by the top-level preprocessor Makefile include.

Risks: Risks are CMake/Automake divergence if source files change.

Test/build signals: Key lines observed here include: libyasm_a_SOURCES += modules/preprocs/cpp/cpp-preproc.c; YASM_MODULES += preproc_cpp.
