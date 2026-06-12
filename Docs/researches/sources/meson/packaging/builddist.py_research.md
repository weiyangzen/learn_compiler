# Research: sources/meson/packaging/builddist.py

## Purpose
This release helper creates Python source and wheel distributions from a clean copy of the repository's Git state. It is intended to be run from the Meson source root.

## Important APIs/Data Structures
The script has no functions or classes. Top-level variables define `distgendir`, `dist`, and `.git` paths. It uses `pathlib.Path` for path handling and `shutil`/`subprocess` for filesystem and build actions.

## Control Flow
On execution, it deletes and recreates `dist`, deletes and recreates `distgendir`, copies `.git` into `distgendir`, runs `git reset --hard` in `distgendir`, runs `python3 setup.py sdist bdist_wheel`, copies generated artifacts from `distgendir/dist` into `dist`, and removes `distgendir`.

## Dependencies
Dependencies are Python's `pathlib`, `shutil`, and `subprocess`, plus external `git`, `python3`, `setup.py`, and Python packaging tooling needed for `sdist` and `bdist_wheel`.

## Integration Points
The output `dist/` directory is consumed by release packaging workflows such as Debian, MSI, or upload automation. The script assumes a Git checkout and a legacy-compatible `setup.py` entry point.

## Risks
The script runs `git reset --hard` in the generated directory, so correctness depends on copying the intended `.git` metadata and running from the source root. It deletes local `dist` and `distgendir` directories unconditionally. It does not isolate Python packaging dependencies or validate resulting artifacts beyond subprocess return codes.

## Test/Build Signals
Successful signals are generated files in `dist/` and zero exit status from `git reset --hard` and `python3 setup.py sdist bdist_wheel`. Downstream signals include installing the wheel/sdist and running command tests against installed Meson.
