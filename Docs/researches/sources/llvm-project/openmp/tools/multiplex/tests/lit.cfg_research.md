# Research: sources/llvm-project/openmp/tools/multiplex/tests/lit.cfg

## Purpose
This Python lit configuration defines how OMPT multiplex `.c` tests are discovered, compiled, run, and checked.

## Important APIs/data structures
Important config fields include `config.name`, `config.suffixes`, `config.test_source_root`, `config.test_exec_root`, `config.test_format`, `config.test_flags`, `config.environment`, `config.available_features`, and `config.substitutions`. The helper `append_dynamic_library_path` updates `PATH`, `DYLD_LIBRARY_PATH`, or `LD_LIBRARY_PATH`.

## Control flow
The file sets the suite name and source/exec roots, builds compiler flags from OpenMP header/library directories, callback include directories, rpaths, OpenMP flags, and extra flags, imports selected environment variables, exposes compiler features, updates runtime library search paths, performs Darwin-specific rpath and SDK handling, adds a Linux feature, then defines substitutions such as `%libomp-tool`, `%libomp-compile`, `%libomp-run`, `%sort-threads`, and `FileCheck`.

## Dependencies
It depends on Python modules `os`, `re`, `subprocess`, and `lit.formats`, plus site-configured values such as `omp_header_dir`, `omp_library_dir`, `ompt_print_callback_dir`, `test_c_compiler`, and `test_filecheck`.

## Integration points
The substitutions are consumed by the test files' RUN lines. Dynamic library path setup lets the generated test tools and OpenMP runtime load correctly during lit execution.

## Risks
Environment parsing for `CHECK_OPENMP_ENV` assumes `name=value` tokens without embedded spaces or additional `=` characters. Platform-specific rpath and library path handling must stay aligned with how tools are built.

## Test/build signals
A configured lit run should discover `.c` files, compile applications with `%libomp-compile`, compile shared OMPT tools with `%libomp-tool`, execute `%libomp-run`, and pipe output through FileCheck.
