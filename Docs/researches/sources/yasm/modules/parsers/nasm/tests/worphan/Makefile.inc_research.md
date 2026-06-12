# Research: sources/yasm/modules/parsers/nasm/tests/worphan/Makefile.inc

Purpose: Registers the NASM orphan-label warning fixture and its expected outputs for the warning-enabled sub-suite.

Important APIs/data structures: This is build metadata rather than runtime C code. Its important structures are Automake/CMake variables, module registrations, test lists, distribution lists, include directives, and generated-file rules.

Control flow: During build-system processing, this file appends sources/tests or includes nested build fragments. The order matters because generated files and sub-suite includes must exist before dependent targets or `TESTS` entries are evaluated.

Dependencies: It depends on the source and fixture paths named inside the file. For generated NASM/GAS preprocessor/parser paths, it also depends on helper generators and expected output files distributed next to the assembly tests.

Integration points: It is included by the parent NASM tests Makefile.

Risks: Risks are losing coverage of `-Worphan-labels` when modifying warning handling.

Test/build signals: Key lines observed here include: TESTS += modules/parsers/nasm/tests/worphan/nasm_worphan_test.sh; EXTRA_DIST += modules/parsers/nasm/tests/worphan/nasm_worphan_test.sh; EXTRA_DIST += modules/parsers/nasm/tests/worphan/orphanwarn.asm; EXTRA_DIST += modules/parsers/nasm/tests/worphan/orphanwarn.errwarn; EXTRA_DIST += modules/parsers/nasm/tests/worphan/orphanwarn.hex.
