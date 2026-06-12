# Research: sources/llvm-project/openmp/libompd/gdb-plugin/CMakeLists.txt

## Purpose
This CMake file builds and installs the Python/C extension components of the OMPD GDB plugin.

## Important APIs/Data Structures
It configures include directories for OMPD/libomp/Python, defines a custom command that copies the `ompd` Python package into the build tree, creates target `ompd_gdb_plugin`, builds module library `ompdModule` from `ompdModule.c` and `ompdAPITests.c`, and installs the package under `share/gdb/python`.

## Control Flow
CMake copies Python sources when the generated `python-module/ompd/__init__.py` output is needed. The module library has an empty prefix and outputs into the copied Python package directory. Both plugin and module are registered with the OpenMP meta-target.

## Dependencies
It depends on `OMPD_INCLUDE_PATH`, `LIBOMP_INCLUDE_DIR`, `LIBOMP_SRC_DIR`, `Python3_INCLUDE_DIRS`, `Python3_LIBRARIES`, `CMAKE_DL_LIBS`, and `openmp_register_meta_dep`.

## Integration Points
The install rule places the Python package where GDB can load it. The binary `ompdModule` is imported by the Python plugin code to call OMPD APIs.

## Risks
The install pattern gives execute permissions specifically to `ompdModule.so`; platform-specific extension suffixes may require care. Python and libompd ABI mismatches would surface at plugin load time.

## Test/Build Signals
Successful build creates `python-module/ompd/` and `ompdModule` in it. GDB plugin tests or manual `gdb -x .../__init__.py` validate runtime load.
