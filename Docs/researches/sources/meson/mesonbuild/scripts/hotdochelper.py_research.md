# Research: sources/meson/mesonbuild/scripts/hotdochelper.py

## Purpose
Runs hotdoc documentation commands with Meson-provided environment adjustments and optionally installs generated documentation.

## Important APIs/Data Structures
The global `parser` accepts install path, extension paths, project metadata, build dir, and doc dir. `run(argv)` is the only entry point.

## Control Flow
`run()` parses known helper options and leaves the remaining arguments as the hotdoc command. It appends `--extra-extension-path` values to `PYTHONPATH`, runs the command in the build directory, and if requested copies the generated install subdirectory to the destination documentation directory.

## Dependencies
Uses standard `subprocess`, `shutil`, and `os`, plus Meson's `destdir_join` helper for install path correctness.

## Integration Points
Used by Meson's hotdoc module integration as a build/install wrapper. It obeys `DESTDIR` and a Meson-computed `docdir`.

## Risks
The script assumes `options.extra_extension_path` is iterable and `options.builddir` is valid. Installation removes the destination tree before copying. It does not validate the hotdoc command beyond its return code.

## Test/Build Signals
Successful generation returns the hotdoc exit code `0`; installation should replace the target doc directory. Tests should check `PYTHONPATH` composition, command cwd, nonzero command propagation, and DESTDIR joins.
