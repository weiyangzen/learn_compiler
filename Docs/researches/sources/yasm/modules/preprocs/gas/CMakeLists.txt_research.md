# Research: sources/yasm/modules/preprocs/gas/CMakeLists.txt

Purpose: Registers the GAS preprocessor module for CMake with `gas-preproc.c` and `gas-eval.c`.

Important APIs/data structures: This is build metadata rather than runtime C code. Its important structures are Automake/CMake variables, module registrations, test lists, distribution lists, include directives, and generated-file rules.

Control flow: During build-system processing, this file appends sources/tests or includes nested build fragments. The order matters because generated files and sub-suite includes must exist before dependent targets or `TESTS` entries are evaluated.

Dependencies: It depends on the source and fixture paths named inside the file. For generated NASM/GAS preprocessor/parser paths, it also depends on helper generators and expected output files distributed next to the assembly tests.

Integration points: It maps the `preproc_gas` module name to implementation and evaluator sources.

Risks: Risks are omitting evaluator changes from one build system.

Test/build signals: Key lines observed here include: YASM_ADD_MODULE(preproc_gas.
