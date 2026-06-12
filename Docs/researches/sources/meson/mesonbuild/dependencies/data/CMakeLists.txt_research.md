# Research: sources/meson/mesonbuild/dependencies/data/CMakeLists.txt

## Purpose
This CMake template is used by `CMakeDependency` to run `find_package()` for a generic dependency and expose normalized package result variables to Meson's CMake trace parser.

## Important APIs and Data Structures
The template expects command-line variables such as `NAME`, `VERSION`, `COMPS`, `STATIC`, and `ARCHS`. It sets normalized output variables `PACKAGE_FOUND`, `PACKAGE_VERSION`, `PACKAGE_INCLUDE_DIRS`, `PACKAGE_DEFINITIONS`, `PACKAGE_LIBRARIES`, and `PACKAGE_NOT_FOUND_MESSAGE`.

## Control Flow
The script uppercases the package name, optionally enables `<NAME>_USE_STATIC_LIBS`, and loops over architecture candidates. Each iteration calls `find_package()` with or without a version and components. If the package is not found and `ARCHS` still has entries, it assigns the next `CMAKE_LIBRARY_ARCHITECTURE` and retries. On success it probes common CMake variable names for version, libraries, includes, and definitions, then assigns normalized Meson variables.

## Dependencies
It depends on a surrounding generated CMake file that has already called `cmake_minimum_required()` and `project()`. It uses CMake built-ins including `cmake_policy`, `string(TOUPPER)`, `find_package`, `list`, and variable indirection.

## Integration Points
`CMakeDependency._setup_cmake_dir()` prepends project/language setup to this template and writes it into a temporary CMake build directory. `CMakeTraceParser` later reads the normalized variables from trace output.

## Risks
CMake package variables are not standardized, so the script checks common names but can miss package-specific conventions. The static variable uses `"True"` while `CMakeDependency` currently passes `ON` or `OFF`, so generic static influence may depend on package behavior elsewhere. Variable indirection must remain valid when package names contain unusual casing.

## Test and Build Signals
Signals include `PACKAGE_FOUND` becoming true, `PACKAGE_VERSION` being populated from any recognized version variable, and normalized include/definition/library lists in trace output. Tests should cover versioned and unversioned `find_package()`, component lists, architecture retry, and not-found messages.
