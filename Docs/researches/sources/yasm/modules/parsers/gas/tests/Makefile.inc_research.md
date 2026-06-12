# Research: sources/yasm/modules/parsers/gas/tests/Makefile.inc

Purpose: Registers the main GAS parser test script and distributes the GAS ELF-oriented assembly fixtures plus expected `.hex`/`.errwarn` files.

Important APIs/data structures: This is build metadata rather than runtime C code. Its important structures are Automake/CMake variables, module registrations, test lists, distribution lists, include directives, and generated-file rules.

Control flow: During build-system processing, this file appends sources/tests or includes nested build fragments. The order matters because generated files and sub-suite includes must exist before dependent targets or `TESTS` entries are evaluated.

Dependencies: It depends on the source and fixture paths named inside the file. For generated NASM/GAS preprocessor/parser paths, it also depends on helper generators and expected output files distributed next to the assembly tests.

Integration points: It includes the bin subdirectory Makefile and adds `gas_bin_test.sh`, so this file is the aggregator for both GAS parser test suites.

Risks: Risks are stale fixture lists or mismatched expected files when adding/removing GAS cases.

Test/build signals: Key lines observed here include: TESTS += modules/parsers/gas/tests/gas_test.sh; EXTRA_DIST += modules/parsers/gas/tests/gas_test.sh; EXTRA_DIST += modules/parsers/gas/tests/dataref-imm.asm; EXTRA_DIST += modules/parsers/gas/tests/dataref-imm.hex; EXTRA_DIST += modules/parsers/gas/tests/datavis.asm; EXTRA_DIST += modules/parsers/gas/tests/datavis.errwarn.
