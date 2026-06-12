# Research: sources/yasm/modules/parsers/gas/tests/bin/Makefile.inc

Purpose: Registers GAS binary-output fixtures and expected results for comments, Intel syntax, labels, macros, `.set`, strings, and `.rept` behavior.

Important APIs/data structures: This is build metadata rather than runtime C code. Its important structures are Automake/CMake variables, module registrations, test lists, distribution lists, include directives, and generated-file rules.

Control flow: During build-system processing, this file appends sources/tests or includes nested build fragments. The order matters because generated files and sub-suite includes must exist before dependent targets or `TESTS` entries are evaluated.

Dependencies: It depends on the source and fixture paths named inside the file. For generated NASM/GAS preprocessor/parser paths, it also depends on helper generators and expected output files distributed next to the assembly tests.

Integration points: It is included from the parent GAS tests Makefile, so it contributes distribution files and the bin test script.

Risks: Risks are missing `.hex`/`.errwarn` entries for new bin-only regressions.

Test/build signals: Key lines observed here include: TESTS += modules/parsers/gas/tests/bin/gas_bin_test.sh; EXTRA_DIST += modules/parsers/gas/tests/bin/gas_bin_test.sh; EXTRA_DIST += modules/parsers/gas/tests/bin/gas-comment.asm; EXTRA_DIST += modules/parsers/gas/tests/bin/gas-comment.errwarn; EXTRA_DIST += modules/parsers/gas/tests/bin/gas-comment.hex; EXTRA_DIST += modules/parsers/gas/tests/bin/gas-intel_syntax-noprefix.asm.
