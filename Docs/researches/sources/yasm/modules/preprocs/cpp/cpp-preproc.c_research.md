# Research: sources/yasm/modules/preprocs/cpp/cpp-preproc.c

Purpose: Implements a preprocessor module that invokes an external C preprocessor and streams its output to Yasm.

Important APIs/data structures: `yasm_preproc_cpp` stores the base module, input filename, generated command line, dependency command line, pipe/file handles, output filename, include directories, predefines/undefines, and state flags such as `CPP_HAS_BEEN_INVOKED`. `cpp_arg_entry` records queued command-line arguments.

Control flow: Creation builds state and argument lists. Helper logic constructs CPP command lines, invokes the external preprocessor on first input, reads preprocessed lines, tracks dependency generation, and cleans temporary resources in destroy. Module callbacks implement include, predefine, undefine, builtin, and standard macro hooks.

Dependencies: Includes `util.h` and `libyasm.h`, uses file/process helpers, memory utilities, string argument accumulation, and the `yasm_preproc_module` interface.

Integration points: Registered as `yasm_cpp_LTX_preproc` and accepted by the GAS parser preprocessor list. CPP line markers are later interpreted by GAS parser line-marker handling.

Risks: Command-line construction has fixed buffers and shell/process portability concerns. Correct diagnostics depend on CPP line marker preservation and parser-side interpretation. Dependency generation and cleanup flags must stay synchronized.

Test/build signals: Build metadata in `preprocs/cpp/Makefile.inc` and `CMakeLists.txt` compiles this module. GAS parser line-marker tests are the likely behavioral signal when CPP preprocessing is selected.
