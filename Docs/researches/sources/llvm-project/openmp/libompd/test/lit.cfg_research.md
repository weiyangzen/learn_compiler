# Research: sources/llvm-project/openmp/libompd/test/lit.cfg

## Purpose
This lit configuration defines how libompd C tests are discovered, compiled, and executed under GDB with the OMPD Python plugin loaded.

## Important APIs/Data Structures
- `append_dynamic_library_path` updates `PATH`, `DYLD_LIBRARY_PATH`, or `LD_LIBRARY_PATH` for runtime library discovery.
- `config.name`, `config.suffixes`, `config.test_source_root`, and `config.test_exec_root` define the lit suite.
- `%gdb-compile`, `%gdb-run`, `%gdb-test`, `%ompt-tool`, `%test_c_compiler`, and `FileCheck` substitutions are the core test command API.
- `config.test_flags` adds include paths for the test source root and OMPT headers plus library search paths.

## Control Flow
lit imports this file, initializes suite metadata, adds dynamic library paths for libomp and libompd, exposes Linux as an available feature, forwards selected environment variables, and registers command substitutions. Individual `.c` tests then use those substitutions in `// RUN:` lines.

## Dependencies
The file depends on Python lit, a configured OpenMP test compiler, FileCheck, GDB, the libompd GDB plugin path, OMPT include directories, runtime library directories, and build-system-provided `config.*` values.

## Integration Points
Every listed `libompd/test/api_tests/*.c` and `libompd/test/openmp_examples/*.c` file relies on this configuration. It connects compiled test binaries to `gdb-plugin/python-module/ompd/__init__.py` and `test.cmd` or per-test command files.

## Risks
The suite is path-sensitive: stale build directories, missing GDB, absent FileCheck, or incorrect dynamic-library paths break tests before OMPD logic is reached. Environment forwarding can make behavior depend on user `OMP_NUM_THREADS` or Intel compiler license variables.

## Test/Build Signals
Successful lit discovery should show the `ompd-test` suite and `.c` tests. Test execution should compile with `-fopenmp -g -gdwarf-4`, load the OMPD plugin, and satisfy FileCheck patterns.
