# Research: sources/meson/meson.py

## Purpose
Executable Meson entry point used when running the project uninstalled or from a checkout.

## Important APIs/Data Structures
Important APIs are Python's `sys.version_info`, `Path(sys.argv[0]).resolve()`, `sys.path.insert`, and `mesonbuild.mesonmain.main()`. The script itself exposes no library API; it is a command wrapper.

## Control Flow
It checks for Python 3.10 or newer before importing Meson modules, resolves the script path, prepends the adjacent source directory when `mesonbuild` exists beside the script, imports `mesonmain`, and exits with the return code from `mesonmain.main()`.

## Dependencies
Depends on Python 3.10+, `pathlib`, `sys`, and the adjacent `mesonbuild` package.

## Integration Points
Integrates command-line invocation with the package implementation and protects source-tree execution from a polluted `PYTHONPATH` by prioritizing local modules.

## Risks
Risks include misleading behavior if the script is symlinked into a layout with an unintended adjacent `mesonbuild`, and inability to run at all on older Python versions even for help output.

## Test/Build Signals
Build/test signals are invoking `./meson.py --help`, setup/compile commands from manual tests, and CI workflows that call `meson.py` directly for website and stable-builddir checks.
