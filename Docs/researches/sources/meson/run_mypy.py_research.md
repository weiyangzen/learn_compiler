# Research: sources/meson/run_mypy.py

## Purpose
This script runs mypy over Meson's typed subset, optionally over selected files and multiple supported Python versions.

## Important APIs/Data Structures
Global `modules` lists fully typed packages and individual Meson files. Global `additional` lists partially typed or supporting files checked together with the typed set. `check_mypy()` validates mypy is importable and at least version `0.812`. `main()` parses CLI options, filters requested files, constructs mypy commands, optionally clears the terminal, and runs checks concurrently across Python versions.

## Control Flow
If `--mypy` is not supplied, `check_mypy()` validates the importable mypy module. CLI `files` are accepted only when they match or are under entries in `modules` or `additional`; other paths are skipped with an informational message unless quiet. With no explicit files, the full configured lists are checked. `--allver` expands versions from default through supported `3.x` minors up to the running interpreter. A thread pool runs one mypy subprocess per selected version, captures output, prints results, and returns the maximum exit code.

## Dependencies
Dependencies include `pathlib.Path`, `argparse`, `concurrent.futures`, `os`, `subprocess`, `sys`, `typing`, and Meson's `version_compare()`. Runtime mypy is either an importable module or an executable path from `--mypy`.

## Integration Points
This is Meson's type-check gate. It includes `mesonbuild/utils/` and `mesonbuild/wrap/`, covering several files in this work item. It can be called by CI, developers, or pre-submit jobs and works from the Meson source root.

## Risks
The typed subset is manually curated, so newly typed modules must be added or they will be skipped. Prefix matching can include unintended children if path naming overlaps. Running `--allver` concurrently can increase CPU and memory use. `range(10, sys.version_info[1])` means Python-version coverage depends on the interpreter running the script.

## Test/Build Signals
The direct signal is mypy exit code and output. A clean run over `mesonbuild/utils/`, `mesonbuild/wrap/`, and listed additional files indicates type-level compatibility for these areas. CI should treat nonzero return as failure.
