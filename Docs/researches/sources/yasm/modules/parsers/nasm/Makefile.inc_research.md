# Research: sources/yasm/modules/parsers/nasm/Makefile.inc

Purpose: Adds NASM parser implementation files, generated parser/token sources, standard macro generation, and NASM/TASM parser modules to the Automake build.

Important APIs/data structures: This is build metadata rather than runtime C code. Its important structures are Automake/CMake variables, module registrations, test lists, distribution lists, include directives, and generated-file rules.

Control flow: During build-system processing, this file appends sources/tests or includes nested build fragments. The order matters because generated files and sub-suite includes must exist before dependent targets or `TESTS` entries are evaluated.

Dependencies: It depends on the source and fixture paths named inside the file. For generated NASM/GAS preprocessor/parser paths, it also depends on helper generators and expected output files distributed next to the assembly tests.

Integration points: It wires generator dependencies and includes NASM parser tests.

Risks: Risks are generated-file ordering, stale standard macro data, and mismatch with CMake.

Test/build signals: Key lines observed here include: libyasm_a_SOURCES += modules/parsers/nasm/nasm-parser.c; libyasm_a_SOURCES += modules/parsers/nasm/nasm-parser.h; libyasm_a_SOURCES += modules/parsers/nasm/nasm-parser-struct.h; libyasm_a_SOURCES += modules/parsers/nasm/nasm-parse.c; libyasm_a_SOURCES += nasm-token.c; YASM_MODULES += parser_nasm parser_tasm.
