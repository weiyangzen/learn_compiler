# Research: sources/yasm/frontends/tasm/CMakeLists.txt

## Purpose
This CMake file defines the `ytasm` executable, the TASM-compatible frontend. It also generates a `license.c` source fragment used by `tasm.c` for `--license` output.

## Important APIs/Data Structures
Important CMake commands are `INCLUDE_DIRECTORIES`, `ADD_CUSTOM_COMMAND`, `ADD_EXECUTABLE`, `TARGET_LINK_LIBRARIES`, `SET_SOURCE_FILES_PROPERTIES`, and `INSTALL`. The target name is `ytasm`; generated output is `${CMAKE_CURRENT_BINARY_DIR}/license.c`.

## Control Flow
CMake first adds include directories for generated files and shared Yasm frontend headers. It declares a Python `genstring.py` command to transform `COPYING` into `license.c`. It then places executables in `${CMAKE_BINARY_DIR}` and chooses sources/link libraries based on `BUILD_SHARED_LIBS`: shared builds include `yasm-plugin.c` and link `libyasm ${LIBDL}`, static builds link `yasmstd libyasm`.

## Dependencies
It depends on Python, `frontends/yasm/genstring.py`, `COPYING`, `tasm.c`, `tasm-options.c`, libyasm, and optionally dynamic loading support via `LIBDL`.

## Integration Points
The generated `license.c` is included directly by `tasm.c`, and `OBJECT_DEPENDS` forces it to exist before compiling that source. Shared builds integrate with the plugin loader and the standard module plugin.

## Risks
If Python is unavailable or `PYTHON_EXECUTABLE` is unset, license generation fails. Shared/static paths must match compile-time preprocessor expectations in `tasm.c`, especially `CMAKE_BUILD` and `BUILD_SHARED_LIBS`.

## Test/Build Signals
CMake configuration should create target `ytasm`; building should generate `license.c` and link `ytasm`. Runtime smoke tests include `ytasm /h`, `ytasm /version`, and a small TASM-syntax assembly input.
