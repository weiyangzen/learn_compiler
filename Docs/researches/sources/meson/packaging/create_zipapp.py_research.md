# Research: sources/meson/packaging/create_zipapp.py

## Purpose
This script builds a runnable Meson zipapp archive, normally `meson.pyz`, from a Meson source directory.

## Important APIs/Data Structures
It uses an argparse parser with `source`, `--outfile`, `--interpreter`, and `--compress` options. There are no custom functions or classes. The core operation is `zipapp.create_archive()`.

## Control Flow
The script parses CLI options, resolves the source path, creates a temporary directory, copies `meson.py` to `__main__.py`, copies the entire `mesonbuild` package directory, then creates the target zipapp with the requested interpreter shebang and optional compression.

## Dependencies
Dependencies are Python's `argparse`, `pathlib`, `shutil`, `sys`, `tempfile`, and `zipapp`. It requires the source directory to contain `meson.py` and `mesonbuild/`.

## Integration Points
`run_meson_command_tests.py` invokes this script in `test_meson_zipapp()` and verifies the resulting archive can run `--help`. Release workflows can use the resulting `.pyz` as a standalone Python archive.

## Risks
The script copies only `meson.py` and `mesonbuild`, so external data files or packaging metadata not under `mesonbuild` will be absent. It overwrites the requested output target if `zipapp` permits it. Compression can trade startup speed for smaller artifacts.

## Test/Build Signals
The direct test signal is running the produced zipapp with `--help`. Broader confidence comes from using the archive for actual `meson setup` commands in a temporary project.
