# Research: sources/yasm/modules/parsers/tasm/Makefile.inc

Purpose: Registers TASM parser support in the parser build, reusing the NASM parser implementation in TASM mode.

Important APIs/data structures: This is build metadata rather than runtime C code. Its important structures are Automake/CMake variables, module registrations, test lists, distribution lists, include directives, and generated-file rules.

Control flow: During build-system processing, this file appends sources/tests or includes nested build fragments. The order matters because generated files and sub-suite includes must exist before dependent targets or `TESTS` entries are evaluated.

Dependencies: It depends on the source and fixture paths named inside the file. For generated NASM/GAS preprocessor/parser paths, it also depends on helper generators and expected output files distributed next to the assembly tests.

Integration points: It contributes parser_tasm module metadata and includes TASM tests through related build files.

Risks: Risks are NASM/TASM source list divergence if shared parser files move.

Test/build signals: Key lines observed here include: EXTRA_DIST += modules/parsers/tasm/tests/Makefile.inc; include modules/parsers/tasm/tests/Makefile.inc.
