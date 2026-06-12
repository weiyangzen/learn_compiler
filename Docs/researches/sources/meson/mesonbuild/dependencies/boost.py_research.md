# Research: sources/meson/mesonbuild/dependencies/boost.py

## Purpose
This file implements Meson's system dependency detector for Boost. It handles Boost's many installation layouts, library naming conventions, ABI tags, header-only modules, Python module naming variants, static/shared selection, threading variants, and architecture tags.

## Important APIs and Data Structures
`BoostIncludeDir` represents a Boost include root parsed from `boost/version.hpp`, including numeric and string versions. `BoostLibraryFile` parses a Boost library filename into module name, suffix, static/shared status, toolset, architecture, version tag, threading, runtime/debug/Python/STL tags, and exposes matching and argument methods. `BoostDependency` drives discovery and selection. Generated tables `BoostLibrary`, `BoostModule`, and `boost_libraries` encode known Boost module metadata and compile definitions. `boost_arch_map` maps Meson CPU families to Boost architecture tags.

## Control Flow
`BoostDependency.__init__()` forces C++ language, reads buildtype/debug and threading options, validates module names, adds a threads subdependency for `thread`, resolves architecture, and chooses either machine-file paths or root detection. Detection checks roots for include dirs, library dirs, and libraries, then `run_check()` filters libraries by include version and selected modules. Missing libraries can be accepted as header-only modules when matching headers exist, except modules such as `boost_python` that must have a library. On success it records version, compile args, link args, found/missing modules, and root path.

## Dependencies
The file uses regexes, dataclasses, ordering helpers, `Path`, `mlog`, `mesonlib`, `OptionKey`, `DependencyException`, `SystemDependency`, `packages`, `PkgConfigDependency`, and `threads_factory`.

## Integration Points
The module registers `packages['boost'] = BoostDependency`, making it available through lazy dependency lookup. It integrates with machine-file properties `boost_includedir`, `boost_librarydir`, and `boost_root`; pkg-config `boost.pc` for Conan-like layouts; compiler default include/library directories; Meson static preference; `b_vscrt`; and target architecture metadata.

## Risks
Boost library naming is highly variable, and unknown library suffixes are ignored with warnings. The detector enforces a single ABI tag across selected libraries, which avoids incompatible mixes but may reject unusual valid installs. Header-only inference can mask missing binary libraries for modules not listed in `must_have_library`. The generated module metadata is tied to Boost 1.73.0 and must be regenerated when Boost's module set or compile definitions change.

## Test and Build Signals
Signals include debug logs for candidate roots, include dirs, library dirs, filtered libraries, selected modules, and final args. Tests should cover split machine-file roots, pkg-config-provided roots, Windows versioned/prebuilt layouts, Unix system layouts, static/shared selection, threading variants, `b_vscrt` filtering, Python library name variants, header-only modules, and required library modules.
