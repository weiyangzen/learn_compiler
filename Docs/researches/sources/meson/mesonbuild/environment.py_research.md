# Research: sources/meson/mesonbuild/environment.py

## Purpose

This file defines Meson's `Environment` object, the central setup-time container for source/build directories, core configuration data, machine descriptions, binary tables, machine properties, CMake variables, and environment-derived defaults. It is responsible for loading or creating `coredata`, parsing native and cross machine files, applying relevant environment variables on the first invocation, and exposing helper methods that later build and interpreter code use to find install directories, compiler search paths, executable wrappers, and runtime environment variables.

## Important APIs and Data Structures

- `NON_LANG_ENV_OPTIONS` maps process environment variables such as `PKG_CONFIG_PATH`, `CMAKE_PREFIX_PATH`, `LDFLAGS`, and `CPPFLAGS` to Meson option names.
- `build_filename` stores the canonical `meson.build` file name.
- `_get_env_var(for_machine, is_cross, var_name)` implements host/build environment variable lookup, including `*_FOR_BUILD` priority for build-machine values during cross builds.
- `Environment.__init__()` initializes directories, loads or creates `coredata.CoreData`, parses machine files, freezes `PerThreeMachineDefaultable` and `PerMachineDefaultable` state, applies environment defaults, and configures `exe_wrapper`, default CMake, default pkg-config, and wrap resolver placeholders.
- `self.options` holds machine-file options as `OptionKey` keyed values. `self.env_opts` separately stores environment-sourced language args that need compiler-specific interpretation later.
- `self.machines`, `self.binaries`, `self.properties`, and `self.cmakevars` are per-machine containers derived from `envconfig`, native files, cross files, and defaults.
- `mfilestr2key()` and `_load_machine_file_options()` translate machine-file option strings and sections into typed `OptionKey` entries, including deprecation handling.
- Directory accessors such as `get_prefix()`, `get_libdir()`, `get_bindir()`, and `get_shared_lib_dir()` expose normalized install layout values from `coredata.optstore`.
- Compiler/system helpers include `get_compiler_system_lib_dirs()`, `get_compiler_system_include_dirs()`, `add_lang_args()`, and `update_build_machine()`.

## Control Flow

Construction starts by establishing the source and build directories. When a build directory is supplied, the private, log, and info directories are created, then `coredata.load()` is attempted. Missing coredata creates a fresh `CoreData`; version mismatch or recoverable Meson exceptions can trigger regeneration using stored command-line options.

The environment then builds mutable defaultable containers for machines, binaries, properties, and CMake variables. Build-machine defaults are detected immediately, native files optionally override build configuration, and cross files optionally override host and target configuration. Cross-file options take precedence, while per-machine native-file options are preserved under the build machine when appropriate.

After machine data is defaulted, the host machine is passed into the option store for machine-aware directory handling. Environment variables are applied in three passes: default options, default binaries, and default properties. Only first invocation gets language and linker flags from the environment; non-language path options can be copied into `self.options` if not already set by machine files. Finally, build-machine-only option filtering, executable wrapper discovery, and default tool command lists complete setup.

Runtime helper methods are mostly direct queries into the stored state. The compiler search-dir methods scan detected compilers for GCC or Clang support and either invoke `-print-search-dirs` or ask the compiler for default include directories. `need_exe_wrapper()` combines explicit machine properties, cross-build state, and `machine_info_can_run()` to decide whether host executables need wrapping.

## Dependencies

This file depends heavily on Meson's configuration modules: `cmdline`, `coredata`, `machinefile`, `options`, `envconfig`, `compilers`, `mesonlib`, `mlog`, and `programs.ExternalProgram`. It also uses standard `os`, `re`, `itertools`, `collections`, and typing facilities. Cross-machine abstractions come from `mesonlib` (`MachineChoice`, `PerMachine`, `PerMachineDefaultable`, `PerThreeMachineDefaultable`) and `envconfig` (`MachineInfo`, `BinaryTable`, `Properties`, `CMakeVariables`).

## Integration Points

`Environment` is consumed by the interpreter, dependency lookup, compiler detection, backends, and target creation. The interpreter later updates `coredata` with project options, uses environment directories for file normalization, and consults `wrap_resolver` for subprojects. Compiler holders use `environment.get_source_dir()` and `get_build_dir()` to turn include directories and source files into absolute paths. Dependency fallback logic reads `environment.wrap_resolver`, `environment.coredata`, and the machine-aware dependency cache.

The option initialization path integrates command-line options, native/cross machine files, environment variables, and backend option initialization. `add_lang_args()` is especially important because compiler detection calls it before a compiler exists, while still preserving Autotools-compatible behavior where environment compiler flags may also feed linker flags for compiler drivers.

## Risks

Option precedence is subtle: command line, native files, cross files, and environment variables are deliberately not equivalent, and `env_opts` exists because environment language flags are treated differently from `-D*_args`. Changes in this area can silently alter build reproducibility. Cross-build behavior is also sensitive because `*_FOR_BUILD`, build-machine option filtering, `MachineChoice` defaults, and executable wrapper logic all interact.

Machine-file parsing carries compatibility risk because deprecated `[paths]`, deprecated compiler properties, subproject option section syntax, and build options in cross files still need warnings rather than abrupt behavior changes. Compiler search-dir helpers assume GCC/Clang output formats and colon-separated library paths, which can be fragile on unusual toolchains.

## Test and Build Signals

Useful validation signals include Meson setup and reconfigure scenarios covering fresh builds, existing coredata, Meson version mismatch, broken coredata recovery, native files, cross files, and environment variable defaults. Cross-build tests should exercise `*_FOR_BUILD`, `needs_exe_wrapper`, `exe_wrapper`, and host/build machine distinction. Compiler detection tests should check that `add_lang_args()` preserves environment flags and that `LDFLAGS`/`CPPFLAGS` are distributed to the expected language option keys.
