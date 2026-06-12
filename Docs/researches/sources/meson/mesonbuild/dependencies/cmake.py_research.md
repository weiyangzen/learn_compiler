# Research: sources/meson/mesonbuild/dependencies/cmake.py

## Purpose
This file implements dependency discovery through CMake. It runs temporary CMake projects with tracing enabled, extracts package variables and imported targets, resolves those targets into Meson compile/link arguments, and provides a fallback for old-style CMake package variables.

## Important APIs and Data Structures
`CMakeInfo` stores module search paths, CMake root, architecture suffixes, and common library search subpaths. `CMakeDependency` inherits `ExternalDependency` and defines cached CMake info, minimum CMake version, generator choices, working generator cache, module/component mapping hooks, and target/variable extraction logic. `sort_link_args()` deduplicates and sorts link arguments while preserving `-framework <name>` pairs.

## Control Flow
Initialization selects language support, creates a `CMakeExecutor`, configures a trace parser, obtains cached CMake system information from `CMakePathInfo.txt`, applies `cmake_module_path`, performs a preliminary filesystem check, and calls `_detect_dep()`. `_detect_dep()` writes a temporary CMake project, tries generators, parses trace output, checks `PACKAGE_FOUND`, extracts version, maps modules, guesses imported targets if possible, and otherwise falls back to `PACKAGE_INCLUDE_DIRS`, `PACKAGE_DEFINITIONS`, and `PACKAGE_LIBRARIES`. Imported targets are resolved through `resolve_cmake_trace_targets()`.

## Dependencies
The module depends on `ExternalDependency`, `DependencyException`, `DependencyTypeName`, `CMakeExecutor`, `CMakeTraceParser`, `CMakeException`, `CMakeToolchain`, `CMakeExecScope`, `check_cmake_args`, `resolve_cmake_trace_targets`, `cmake_is_debug`, `mlog`, `importlib.resources`, `Path`, regexes, filesystem utilities, and text wrapping.

## Integration Points
`detect.py` uses `CMakeDependency` as the generic CMake fallback and package-specific factories can subclass or configure it. The CMake data files in `dependencies/data` are loaded via `importlib.resources`. CoreData's CMake state cache and environment scratch directory provide persistent and temporary state. Machine and compiler metadata are passed into generated CMake toolchain files.

## Risks
CMake behavior differs by generator, platform, package style, and imported target quality. The preliminary check may reject packages that CMake itself could find through nonstandard mechanisms. Old-style variable extraction is less reliable than imported targets and must interpret `debug`, `optimized`, and `general` link keywords. Trace parsing failures are fatal for required dependencies. Temporary build dirs are reused per dependency name and must clear stale CMake cache files between generator attempts.

## Test and Build Signals
Signals include temporary `cmake_<name>` directories, generated `CMakeLists.txt` included in CI logs, trace output containing `PACKAGE_FOUND`, and final compile/link args. Tests should cover imported targets, old-style variables, component/module requests, optional modules, generator fallback, custom `cmake_module_path`, architecture retry, framework link args, and failure messages listing valid targets.
