# Research: sources/meson/mesonbuild/modules/cmake.py

## Purpose

`cmake.py` implements Meson's `cmake` module. It can generate CMake package config/version files, configure CMake subprojects, expose CMake target information back to Meson, and construct options for CMake subproject import.

## Important APIs and Data Structures

- `CMakeSubproject` wraps a `SubprojectHolder` with methods for `get_variable`, `dependency`, `include_directories`, `target`, `target_type`, `target_list`, and `found`.
- `CMakeSubprojectOptions` stores raw `cmake_options` and `TargetOptions`, exposing mutation methods for defines, override options, install flags, compile args, link args, and clear.
- `CmakeModule` registers `write_basic_package_version_file`, `configure_package_config_file`, `subproject`, and `subproject_options`.
- `PACKAGE_INIT_*` string constants reproduce CMake `configure_package_config_file()` initialization behavior.
- `COMPATIBILITIES` defines supported version-file compatibility modes.

## Control Flow

`detect_cmake()` finds `cmake`, runs `--system-information` with candidate generators, extracts `CMAKE_ROOT`, and caches the result. `write_basic_package_version_file()` locates CMake's compatibility template, computes `sizeof(void *)` through a C or C++ compiler, configures a scratch `*ConfigVersion.cmake`, and returns installable `build.Data`.

`configure_package_config_file()` resolves the input template, computes output and install paths, converts dict configuration to `ConfigurationData`, computes package-relative paths, optionally adds `/usr/lib` symlink handling, calls `create_package_file()`, marks configuration used, registers the input as a build definition file, and appends install data. `subproject()` forwards to `interpreter.do_subproject(..., force_method='cmake')` and wraps successful CMake subprojects in `CMakeSubproject`.

## Dependencies

The module depends on Meson CMake helper types (`TargetOptions`, `cmake_defines_to_args`, `CMakeDependency`), build data, dependency wrappers, interpreter subproject support, option storage, CMake installation templates, filesystem operations, regex parsing, and compiler size checks.

## Integration Points

It integrates Meson projects with CMake package consumers by generating installable config files. It integrates CMake subprojects into Meson by exposing imported targets as Meson `Target`, `Dependency`, and `IncludeDirs` objects. `CMakeSubprojectOptions` is passed through the interpreter's CMake subproject machinery.

## Risks

`detect_cmake()` relies on parsing textual `--system-information` output. Version-file generation requires a usable C or C++ compiler, even for projects that otherwise may not need one. Package config generation copies mode bits and performs variable replacement line by line; malformed templates or missing variables can produce incorrect CMake files. `CMakeSubproject._args_to_info()` assumes interpreter target info dictionaries contain all expected keys. Default install paths depend on current `libdir` and `prefix` option values.

## Test and Build Signals

Tests should cover package config generation with dict and `ConfigurationData`, compatibility template selection, `/usr/lib` relative path handling, CMake detection failure, missing C/C++ compiler diagnostics, CMake subproject target listing, dependency include-type conversion, and option methods applying both globally and per target.
