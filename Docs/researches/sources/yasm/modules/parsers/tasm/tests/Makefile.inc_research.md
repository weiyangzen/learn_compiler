# Research: sources/yasm/modules/parsers/tasm/tests/Makefile.inc

Purpose: Registers TASM binary parser tests and distributes fixtures for arrays, case handling, strings, DUP, expressions, labels, segments, structures, and reserves.

Important APIs/data structures: This is build metadata rather than runtime C code. Its important structures are Automake/CMake variables, module registrations, test lists, distribution lists, include directives, and generated-file rules.

Control flow: During build-system processing, this file appends sources/tests or includes nested build fragments. The order matters because generated files and sub-suite includes must exist before dependent targets or `TESTS` entries are evaluated.

Dependencies: It depends on the source and fixture paths named inside the file. For generated NASM/GAS preprocessor/parser paths, it also depends on helper generators and expected output files distributed next to the assembly tests.

Integration points: It includes the EXE sub-suite Makefile and adds `tasm_test.sh`.

Risks: Risks are fixture list drift when TASM compatibility behavior changes.

Test/build signals: Key lines observed here include: TESTS += modules/parsers/tasm/tests/tasm_test.sh; EXTRA_DIST += modules/parsers/tasm/tests/tasm_test.sh; EXTRA_DIST += modules/parsers/tasm/tests/array.asm; EXTRA_DIST += modules/parsers/tasm/tests/array.hex; EXTRA_DIST += modules/parsers/tasm/tests/case.asm; EXTRA_DIST += modules/parsers/tasm/tests/case.hex.
