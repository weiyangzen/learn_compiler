# Research: sources/yasm/modules/preprocs/CMakeLists.txt

Purpose: Aggregates CMake inclusion for preprocessor modules in this subset, including cpp, gas, and nasm entries.

Important APIs/data structures: This is build metadata rather than runtime C code. Its important structures are Automake/CMake variables, module registrations, test lists, distribution lists, include directives, and generated-file rules.

Control flow: During build-system processing, this file appends sources/tests or includes nested build fragments. The order matters because generated files and sub-suite includes must exist before dependent targets or `TESTS` entries are evaluated.

Dependencies: It depends on the source and fixture paths named inside the file. For generated NASM/GAS preprocessor/parser paths, it also depends on helper generators and expected output files distributed next to the assembly tests.

Integration points: It is a top-level preprocessor build integration point.

Risks: Risks are adding a preprocessor module to one build system but not this CMake aggregator.

Test/build signals: Key lines observed here include: INCLUDE(preprocs/nasm/CMakeLists.txt); INCLUDE(preprocs/raw/CMakeLists.txt); INCLUDE(preprocs/cpp/CMakeLists.txt); INCLUDE(preprocs/gas/CMakeLists.txt).
