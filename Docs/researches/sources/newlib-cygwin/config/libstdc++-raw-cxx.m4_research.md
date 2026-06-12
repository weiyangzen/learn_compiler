# Research: sources/newlib-cygwin/config/libstdc++-raw-cxx.m4

## Purpose

`libstdc++-raw-cxx.m4` defines include and link flags for GCC target libraries that compile C++ code with `raw_cxx=true` before a normal installed libstdc++ is available.

## Important APIs and Data Structures

- `GCC_LIBSTDCXX_RAW_CXX_FLAGS` is the sole macro.
- It requires `ACX_NONCANONICAL_TARGET`.
- It substitutes `LIBSTDCXX_RAW_CXX_CXXFLAGS` and `LIBSTDCXX_RAW_CXX_LDFLAGS`.

## Control Flow

The macro builds include flags pointing into the sibling `libstdc++-v3` build include directory, target-specific include directory, and `libsupc++` source directory. It sets link flags to the sibling `libstdc++.la` in the build tree, then substitutes both variables.

## Dependencies

It depends on the GCC tree layout, `target_noncanonical`, libtool archive generation for `libstdc++-v3/src/libstdc++.la`, and top-level build/source directory variables.

## Integration Points

Target libraries that need C++ support during a combined GCC build use these substitutions to compile against the just-built libstdc++ headers and library rather than a system installation.

## Risks

The paths assume a combined source/build tree with `../libstdc++-v3`. Standalone builds or reordered build steps can fail if the libstdc++ build products are absent. Incorrect `target_noncanonical` values point at the wrong generated include directory.

## Test and Build Signals

Generated Makefiles should contain the three intended include paths and the build-tree `libstdc++.la`. A combined GCC build should compile raw C++ target libraries without using host/system libstdc++ headers.
