# Research: sources/yasm/modules/preprocs/nasm/CMakeLists.txt

Purpose: Registers NASM preprocessor build steps in CMake, including the `genversion` helper, generated `version.mac`, generated `nasm-version.c`, and preprocessor sources.

Important APIs/data structures: This is build metadata rather than runtime C code. Its important structures are Automake/CMake variables, module registrations, test lists, distribution lists, include directives, and generated-file rules.

Control flow: During build-system processing, this file appends sources/tests or includes nested build fragments. The order matters because generated files and sub-suite includes must exist before dependent targets or `TESTS` entries are evaluated.

Dependencies: It depends on the source and fixture paths named inside the file. For generated NASM/GAS preprocessor/parser paths, it also depends on helper generators and expected output files distributed next to the assembly tests.

Integration points: It wires generated macro data into `nasm-preproc.c` object dependencies.

Risks: Risks are generator ordering and generated-file path mismatches.

Test/build signals: Key lines observed here include: add_executable(genversion preprocs/nasm/genversion.c); add_custom_command(; YASM_GENMACRO(; YASM_ADD_MODULE(preproc_nasm.
