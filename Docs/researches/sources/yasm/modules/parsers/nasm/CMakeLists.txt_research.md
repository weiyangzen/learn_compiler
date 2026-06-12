# Research: sources/yasm/modules/parsers/nasm/CMakeLists.txt

Purpose: Registers the NASM parser module with CMake, including parser sources and generated scanner/parser support expected by the NASM syntax.

Important APIs/data structures: This is build metadata rather than runtime C code. Its important structures are Automake/CMake variables, module registrations, test lists, distribution lists, include directives, and generated-file rules.

Control flow: During build-system processing, this file appends sources/tests or includes nested build fragments. The order matters because generated files and sub-suite includes must exist before dependent targets or `TESTS` entries are evaluated.

Dependencies: It depends on the source and fixture paths named inside the file. For generated NASM/GAS preprocessor/parser paths, it also depends on helper generators and expected output files distributed next to the assembly tests.

Integration points: It contributes to `YASM_MODULES` through `YASM_ADD_MODULE` for parser_nasm and related parser build products.

Risks: Risks are divergence from Automake `Makefile.inc` source lists.

Test/build signals: Key lines observed here include: YASM_GENMACRO(; YASM_ADD_MODULE(parser_nasm.
