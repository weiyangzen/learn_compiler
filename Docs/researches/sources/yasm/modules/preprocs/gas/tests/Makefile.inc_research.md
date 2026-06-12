# Research: sources/yasm/modules/preprocs/gas/tests/Makefile.inc

Purpose: Placeholder/aggregator for GAS preprocessor tests in Automake distribution.

Important APIs/data structures: This is build metadata rather than runtime C code. Its important structures are Automake/CMake variables, module registrations, test lists, distribution lists, include directives, and generated-file rules.

Control flow: During build-system processing, this file appends sources/tests or includes nested build fragments. The order matters because generated files and sub-suite includes must exist before dependent targets or `TESTS` entries are evaluated.

Dependencies: It depends on the source and fixture paths named inside the file. For generated NASM/GAS preprocessor/parser paths, it also depends on helper generators and expected output files distributed next to the assembly tests.

Integration points: It is included by the GAS preprocessor Makefile even when no listed test cases are present here.

Risks: Risks are assuming parser GAS tests cover every preprocessor feature; this include is the natural hook for dedicated preprocessor tests.

Test/build signals: Key lines observed here include: TESTS += modules/preprocs/gas/tests/rawpp_test.sh; EXTRA_DIST += modules/preprocs/gas/tests/rawpp_test.sh; EXTRA_DIST += modules/preprocs/gas/tests/longline.asm; EXTRA_DIST += modules/preprocs/gas/tests/longline.hex.
