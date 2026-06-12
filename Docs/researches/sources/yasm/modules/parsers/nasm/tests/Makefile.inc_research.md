# Research: sources/yasm/modules/parsers/nasm/tests/Makefile.inc

Purpose: Registers the main NASM parser regression script and distributes NASM assembly fixtures with expected output/warning files.

Important APIs/data structures: This is build metadata rather than runtime C code. Its important structures are Automake/CMake variables, module registrations, test lists, distribution lists, include directives, and generated-file rules.

Control flow: During build-system processing, this file appends sources/tests or includes nested build fragments. The order matters because generated files and sub-suite includes must exist before dependent targets or `TESTS` entries are evaluated.

Dependencies: It depends on the source and fixture paths named inside the file. For generated NASM/GAS preprocessor/parser paths, it also depends on helper generators and expected output files distributed next to the assembly tests.

Integration points: It includes the orphan-warning sub-suite Makefile.

Risks: Risks are expected-output drift across parser behavior changes.

Test/build signals: Key lines observed here include: TESTS += modules/parsers/nasm/tests/nasm_test.sh; EXTRA_DIST += modules/parsers/nasm/tests/nasm_test.sh; EXTRA_DIST += modules/parsers/nasm/tests/alignnop16.asm; EXTRA_DIST += modules/parsers/nasm/tests/alignnop16.hex; EXTRA_DIST += modules/parsers/nasm/tests/alignnop32.asm; EXTRA_DIST += modules/parsers/nasm/tests/alignnop32.hex.
