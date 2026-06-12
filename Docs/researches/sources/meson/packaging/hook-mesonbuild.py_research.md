# Research: sources/meson/packaging/hook-mesonbuild.py

## Purpose
This PyInstaller hook tells PyInstaller which Meson data files and dynamically imported modules to include when freezing Meson.

## Important APIs/Data Structures
Global lists `datas` and `hiddenimports` are the PyInstaller hook outputs. `get_all_modules_from_dir(dirname)` maps files in a Meson subpackage directory to fully qualified module names while skipping private names that start with `_`.

## Control Flow
At import time, the hook collects data files from `mesonbuild.scripts`, `mesonbuild.cmake.data`, and `mesonbuild.dependencies.data`. It then extends `hiddenimports` with modules from `mesonbuild/dependencies`, `mesonbuild/modules`, and `mesonbuild/scripts`, followed by explicit distutils modules and `filecmp`.

## Dependencies
Dependencies are `os`, `glob`, and `PyInstaller.utils.hooks.collect_data_files`. It assumes the hook is evaluated from a context where relative Meson package directories are visible.

## Integration Points
`createmsi.py` and `createpkg.py` pass `--additional-hooks-dir=packaging` to PyInstaller so this hook can prevent missing runtime imports/data in frozen Meson executables. It integrates with Meson's lazy dependency/module/script imports and distutils subprocess use.

## Risks
The directory scan includes every non-private file basename, so non-Python files in those directories could become invalid hidden import names. New lazy import locations must be added here or frozen packages may fail only at runtime. Distutils is increasingly deprecated, so explicit hidden imports may need maintenance as Python packaging changes.

## Test/Build Signals
Signals include PyInstaller completing without missing-module warnings, frozen `meson.exe` or macOS bundle running common commands, and package smoke tests that exercise dependencies, modules, scripts, CMake data, and distutils-backed introspection.
