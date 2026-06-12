# Research: sources/meson/mesonbuild/coredata.py

## Purpose
This file defines Meson's persistent build configuration state. It stores compiler maps, dependency caches, option state, CMake state, version metadata, build GUIDs, machine-file paths, and compile/run check caches across Meson invocations.

## Important APIs and Data Structures
Top-level version variables are `version` and `stable_version`. `MesonVersionMismatchException` reports incompatible build directories. `DependencyCacheType`, `DependencySubCache`, and `DependencyCache` manage dependency lookup caching with subkeys for pkg-config and CMake search paths. `CMakeStateCache` stores CMake compiler variables and cache entries. `CoreData` owns persistent state: compilers, options, dependency caches, compiler/run check caches, CMake cache, config files, subproject initialization, GUIDs, and Meson command. Helper functions include `get_genvs_default_buildtype_list()`, `major_versions_differ()`, `load()`, and `save()`.

## Control Flow
`CoreData.__init__()` initializes GUIDs and state, loads cross/native config files, creates the option store, initializes dependency caches per machine, applies cross-build libdir fixup, and initializes built-in options. `__load_config_files()` expands paths, accepts files, rejects directories, copies pipe-like inputs into the scratch directory, searches XDG data locations on non-Windows, and raises for missing files. Compiler option processing registers compiler options, external args/link args for subprojects, base options, then calls `comp.init_from_options()` and emits base option warnings. `save()` writes `coredata.dat` atomically through a temp file after preserving a previous copy.

## Dependencies
The module depends on `mlog`, `options`, pickle, filesystem operations, `uuid`, `lru_cache`, `OrderedDict`, `textwrap`, `MesonException`, `MachineChoice`, `PerMachine`, `PerMachineDefaultable`, `pickle_load`, and `OptionKey`.

## Integration Points
Almost every Meson subsystem reads or writes `CoreData`: environment setup loads machine files, dependency detection consults `deps`, compilers are registered in `compilers`, build options live in `optstore`, and CMake dependency support uses `cmake_cache`. Objective-C and Objective-C++ compiler options are specially routed to `c_std` and `cpp_std`, matching the compiler files in this subset.

## Risks
Persistent pickled state is version-sensitive; `major_versions_differ()` blocks incompatible writes and `pickle_load()` must validate on load. Dependency caching intentionally ignores some dependency kwargs and uses search-path subkeys only for pkg-config/CMake, so new dependency methods need cache review. `BUILTIN_OPTIONS[libdir].default` is mutated for cross builds, which can affect global option defaults. Atomic save depends on filesystem semantics around `os.replace()` and `fsync()`.

## Test and Build Signals
Signals include successful creation and reload of `meson-private/coredata.dat`, `.prev` backup creation, dependency cache hits changing with `pkg_config_path` or `cmake_prefix_path`, and option registration for subprojects. Tests should cover missing/invalid config files, XDG machine-file lookup, cross-build libdir defaulting, buildtype-derived optimization/debug mismatch reporting, and Objective-C/Objective-C++ standard option routing.
