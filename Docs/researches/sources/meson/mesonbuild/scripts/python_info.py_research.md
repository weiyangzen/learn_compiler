# Research: sources/meson/mesonbuild/scripts/python_info.py

## Purpose
Prints JSON describing the running Python interpreter's sysconfig variables, install paths, ABI suffixes, platform, virtualenv status, and libpython linking behavior.

## Important APIs/Data Structures
`get_distutils_paths()` and `get_install_paths()` compute installation schemes with Debian-specific fallback behavior. `links_against_libpython()` determines whether extension modules link against libpython. The final output is a JSON object with `variables`, `paths`, `sysconfig_paths`, `install_paths`, and interpreter metadata.

## Control Flow
The script removes `mesonbuild.scripts` from `sys.path[0]` when needed, imports sysconfig, selects a scheme, handles Debian `deb_system`, computes extension suffix and limited API suffix, detects PyPy and free-threaded CPython, then prints JSON.

## Dependencies
Uses Python standard `sysconfig`, `distutils` fallback APIs, and importlib machinery. It is intentionally compatible with older Python versions.

## Integration Points
Used by Meson's Python module/interpreter detection to query interpreter-specific build and install configuration from the interpreter itself.

## Risks
Behavior varies across Python versions, Debian patches, PyPy, virtualenvs, and free-threaded builds. Distutils fallback is deprecated but still required for old or patched interpreters.

## Test/Build Signals
Tests should parse the JSON and verify key presence for multiple Python interpreters. Build signals include correct extension suffixes, installation directories, and `link_libpython` decisions.
