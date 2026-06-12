# Research: sources/yasm/tools/python-yasm/setup.py

## Purpose
`setup.py` builds the `yasm` Python extension from a generated `python-setup.txt` configuration. It adapts include flags, source lists, and compiler options from the Yasm build into a Cython/distutils extension build.

## Important APIs/Data Structures
- `ReadSetup(filename)` parses `key=value` lines into a dictionary.
- `ParseCPPFlags(flags)` separates `-I` include directories from other preprocessor/compiler flags and injects internal Yasm defines.
- `ParseSources(src, srcdir)` filters the configured source list to `.c` files and resolves missing relative files through `srcdir`.
- `RunSetup(incldir, cppflags, sources)` calls `distutils.core.setup()` with an `Extension('yasm', ...)` and `Cython.Distutils.build_ext`.

## Control Flow
At script entry, the file reads `python-setup.txt`, parses includes and sources, appends `yasm_python.c`, suppresses GCC warnings when configured, and invokes distutils. The source-resolution loop preserves current-directory generated files while falling back to the configured source tree.

## Dependencies
This script depends on Python distutils, Cython's `build_ext`, `python-setup.txt`, generated `yasm_python.c`, and the C sources named in the setup file. It also relies on Yasm internal C headers because it adds `YASM_LIB_INTERNAL`, `YASM_BC_INTERNAL`, and `YASM_EXPR_INTERNAL`.

## Integration Points
It is the bridge between the autotools/C build and the Python binding test suite. `tests/python_test.sh` expects the built extension under `build/lib.*` and prepends both the source binding directory and build output to `sys.path`.

## Risks
The parser assumes every setup line contains `=` and leaves trailing newlines in values unless callers strip them. `ParseCPPFlags` handles only separated `-I...` forms, not `-I dir`. The build uses legacy distutils/Cython APIs and Python 2-era binding tests, so modern Python environments may fail before extension behavior is exercised.

## Test/Build Signals
A useful signal is whether `python setup.py build_ext` can consume the generated setup file and produce `build/lib.*/yasm.*`. The repository test hook is `tools/python-yasm/tests/python_test.sh`, enabled from `tests/Makefile.inc` when `HAVE_PYTHON_BINDINGS` is true.
