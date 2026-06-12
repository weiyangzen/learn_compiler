# Research: sources/yasm/modules/parsers/tasm/tests/exe/Makefile.inc

Purpose: Registers the TASM DOS EXE fixture and expected output for the executable-format sub-suite.

Important APIs/data structures: This is build metadata rather than runtime C code. Its important structures are Automake/CMake variables, module registrations, test lists, distribution lists, include directives, and generated-file rules.

Control flow: During build-system processing, this file appends sources/tests or includes nested build fragments. The order matters because generated files and sub-suite includes must exist before dependent targets or `TESTS` entries are evaluated.

Dependencies: It depends on the source and fixture paths named inside the file. For generated NASM/GAS preprocessor/parser paths, it also depends on helper generators and expected output files distributed next to the assembly tests.

Integration points: It is included by the parent TASM tests Makefile.

Risks: Risks are losing dosexe-specific parser coverage when only bin tests are run.

Test/build signals: Key lines observed here include: TESTS += modules/parsers/tasm/tests/exe/tasm_exe_test.sh; EXTRA_DIST += modules/parsers/tasm/tests/exe/tasm_exe_test.sh; EXTRA_DIST += modules/parsers/tasm/tests/exe/exe.asm; EXTRA_DIST += modules/parsers/tasm/tests/exe/exe.hex.
