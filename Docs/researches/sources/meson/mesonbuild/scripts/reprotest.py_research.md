# Research: sources/meson/mesonbuild/scripts/reprotest.py

## Purpose
Runs two clean Meson builds and compares their outputs to detect non-reproducible generated files.

## Important APIs/Data Structures
`add_arguments()` adds `--intermediaries` and Meson setup args. `ReproTester` stores build paths, Meson command, issue list, and intermediary-check flag. Ignore patterns and intermediate extensions control comparison scope.

## Control Flow
`ReproTester.run()` verifies it is in a project root, disables ccache, removes old repro dirs, builds once into `buildrepro`, renames it to `buildrepro.1st`, builds again, compares files both directions, prints results, and cleans up when no issues were found.

## Dependencies
Uses `get_meson_command`, `subprocess`, `pathlib`, `shutil`, and `filecmp`.

## Integration Points
Exposed as a Meson developer command for projects checking reproducibility. It delegates actual setup/compile to the current Meson command.

## Risks
It removes fixed directories `buildrepro` and `buildrepro.1st` in the cwd. Ignored files can hide some differences. Intermediate checking is off by default because object files and class files are commonly nondeterministic.

## Test/Build Signals
Success prints "No differences detected." and returns `0`. Differences print missing or differing files and return the number of issues. Tests should use small fixture projects with known deterministic and nondeterministic outputs.
