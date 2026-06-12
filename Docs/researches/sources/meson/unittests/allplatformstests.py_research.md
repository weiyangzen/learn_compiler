# Research: sources/meson/unittests/allplatformstests.py

## Purpose

`allplatformstests.py` defines `AllPlatformTests`, a large cross-platform unit/regression suite for Meson's command-line behavior, build configuration, compiler/linker detection, generated metadata, installation, distribution, wrapping, test execution, and language-specific integration. The file is deliberately broad: each `test_*` method exercises behavior that either cannot be represented as a simple project test case, needs direct access to Meson internals, needs to inspect generated build metadata, or must run through configure/build/reconfigure/install/test flows.

The suite inherits from `BasePlatformTests`, so most test bodies are concise orchestration around shared helpers such as `init()`, `build()`, `run_tests()`, `introspect()`, `setconf()`, `wipe()`, `new_builddir()`, and path assertions. It targets behavior expected to work on all supported platforms, while individual tests use skip decorators and runtime `SkipTest` checks for toolchain, backend, language, and OS constraints.

## Important APIs And Data Structures

Primary local helpers:

- `temp_filename()` is a context manager that yields a temporary filename, closes the file descriptor immediately, and removes the file on exit. It supports configuration-file tests that need explicit input and output filenames.
- `git_init(project_dir)` initializes a Git repository, pins the initial branch to `master` for newer Git versions, configures identity, and commits all files via `_git_add_all()`.
- `_git_add_all(project_dir)` stages all files and commits them without GPG signing.
- `read_install_logs()` parses `meson-logs/install-log.txt` into `Path` entries, filtering comments.
- `assertFailedTestCount()` runs an `mtest` command and counts failing entries in `testlog.json`.
- `detect_prebuild_env()` and `detect_prebuild_env_versioned()` detect the host C compiler/static linker and compute platform object/shared-library suffixes for prebuilt-library tests.
- `pbcompile()`, `build_static_lib()`, and `build_shared_lib()` compile source files and construct static/shared libraries outside Meson's normal target graph so Meson can later consume them as prebuilt inputs.
- `dist_impl()` builds a temporary VCS-backed project and validates `meson dist` archive formats, checksums, and subproject inclusion behavior.
- `opt_has()`, `mac_ci_delay()`, `get_opts_as_dict()`, `__reconfigure()`, `_test_junit()`, `_check_coverage_files()`, and `__test_multi_stds()` centralize repeated assertions for options, CI timestamp stability, coredata manipulation, JUnit schema validation, coverage artifact checks, and language standard option behavior.

Important imported Meson APIs and structures include:

- `Backend`, `exe_suffix`, `get_fake_env()`, and `get_convincing_fake_env_and_cc()` from `run_tests`.
- `BasePlatformTests` and decorators/helpers from `.helpers`.
- `MachineChoice`, platform predicates, filesystem helpers, command quoting/parsing, `do_conf_file()`, `do_conf_str()`, `default_prefix()`, and exception types from `mesonbuild.mesonlib`.
- `OptionKey`, `ConfigurationData`, `Target.construct_id_from_path()`, `ExternalProgram`, `PkgConfigDependency`, `PackageDefinition`, `WrapException`, `DirectoryLock`, and compiler/linker detection APIs.
- Compiler and linker classes such as `GnuCompiler`, `ClangCompiler`, `IntelGnuLikeCompiler`, Visual Studio and clang-cl compiler classes, `ArLinker`, MSVC linkers, and dynamic-linker mixins.

The dominant data structures under test are Meson introspection JSON objects: build options, targets, target sources, dependencies, machines, tests, benchmarks, install plans, project info, AST nodes, and installed-file maps. Several tests assert exact schema keys, key types, path normalization, target IDs, and subproject attribution.

## Control Flow

Most tests follow one of a few patterns:

- Configure-only tests call `self.init()` with a test case directory and command-line options, then inspect stdout, Meson logs, coredata, generated files, or introspection JSON.
- Configure/build/test flows call `self.init()`, `self.build()`, and `self.run_tests()` to validate end-to-end project behavior.
- Reconfigure tests mutate source timestamps, options, or `coredata.dat`, then call `self.build()`, `self.setconf()`, or `self.init(... --reconfigure/--wipe)` and assert whether the build is no-op, relinks a specific target, or regenerates configuration.
- Installation tests build and install into `self.installdir`, compare actual file trees against expected paths, validate install logs, dry-run behavior, uninstall behavior, tags, install plans, and subproject skipping.
- Tool and backend tests guard with decorators or runtime checks, then invoke command targets such as `clang-format`, `clang-tidy`, `coverage`, `rustdoc`, `clippy`, `dist`, aliases, and run targets.
- Introspection tests either inspect a configured build directory or use source introspection through `introspect_directory()`, then normalize platform/builddir differences and compare against explicit schemas or expected records.
- Compiler/linker tests synthesize fake environments, read environment variables such as `CC`, `CXX`, `AR`, `CPPFLAGS`, `CFLAGS`, `CXXFLAGS`, and `LDFLAGS`, detect compilers/linkers, inspect compile databases, parse generated `build.ninja`, and assert platform-specific classes and flags.

The class is intentionally linear: there is no shared fixture mutation beyond `BasePlatformTests` state and helper methods. Tests that create files in source fixtures use temporary copies, cleanup callbacks, or `try/finally` removal to reduce cross-test contamination.

## Dependencies

Internal dependencies are concentrated in Meson modules:

- Build system state and command behavior: `mesonbuild.coredata`, `mesonbuild.environment`, `mesonbuild.envconfig`, `mesonbuild.machinefile`, `mesonbuild.mlog`, `mesonbuild.mtest`, and Meson command wrappers exposed by `BasePlatformTests`.
- Compiler/linker detection: `mesonbuild.compilers`, compiler mixin/classes, and `mesonbuild.linkers.linkers`.
- Dependencies and modules: `mesonbuild.dependencies.pkgconfig.PkgConfigDependency`, dependency factory/base modules, `mesonbuild.modules.pkgconfig`, and `mesonbuild.modules.gnome`.
- Packaging/wrap support: `mesonbuild.wrap.wrap.PackageDefinition`, `WrapException`, `mesonbuild.scripts.destdir_join`.
- Build object structures: `Target`, `ConfigurationData`, `Executable`, `SharedLibrary`, and `StaticLibrary`.

External executable dependencies are optional and often skip-gated: `git`, `hg`, `cmake`, `pkg-config`, `xmllint`, `valgrind`, `clang-format`, `clang-tidy`, `c++`, `gettext`, `xgettext`, `gcovr`, `llvm-cov`, `rustdoc`, `clippy-driver`, language compilers, `ninja`, and `lxml` for JUnit schema validation. Platform predicates gate Windows, macOS, Cygwin, DragonFlyBSD, SunOS, Linux, MSYS2, x86/x86_64, Rust, Fortran, ObjC/ObjCPP, and Cython specifics.

Source fixture dependencies are numerous and referenced through `self.common_test_dir`, `self.unit_test_dir`, `self.framework_test_dir`, `self.rust_test_dir`, and `self.fortran_test_dir`. Examples include common cases for trivial builds, configure files, install trees, run targets, TAP tests, link/shared/static projects, generated sources, pkg-config generation, introspection, coverage, custom targets, and language-specific tests.

## Integration Points

This file is a high-value integration layer between Meson's Python internals and its command-line UX:

- CLI integration: validates `meson setup`, `configure`, `compile`, `test`, `install`, `uninstall`, `dist`, `wrap promote`, `devenv`, `unstable-coredata`, source introspection, and command help/documentation alignment.
- Backend integration: exercises Ninja-specific rebuild detection, generated `build.ninja` inspection, target aliases, custom targets, coverage targets, Rust/Fortran targets, and backend argument forwarding; Visual Studio-specific paths are covered where practical.
- Compiler/linker integration: checks environment compiler selection, wrapper compiler handling, static linker detection, LTO flags, response-file support, link-language promotion, assembly compiler preference, standard option negotiation, and prebuilt binary consumption.
- Introspection integration: asserts stable schemas and semantics for `intro-*.json`, `meson-info.json`, project info, dependencies, targets, install plans, AST dumps, and source-only scans.
- Installation and distribution integration: validates install destinations, logs, dry-run behavior, tags, install-plan JSON, subproject skipping, archive formats, checksums, VCS filtering, and subproject inclusion in `dist`.
- Dependency discovery integration: covers pkg-config static and generated files, relocatable pkg-config files, CMake config discovery, CMake parser/prefix-path behavior, cross/native pkg-config variables, Python extension build configuration, and wrap redirects/git wraps.
- Test harness integration: verifies `mtest` repeat, verbosity, suites, setup selection/defaults, wildcard selection, slices, interactive TAP, JUnit XML validity, test reconfiguration, and output handling.

## Risks

- The file is large and covers many unrelated behavioral domains, so regressions can be hard to localize and skipped tests may hide broken behavior on machines without optional tools.
- Many assertions depend on exact stdout/stderr snippets, introspection schemas, path strings, generated target IDs, and ordering. These are useful compatibility checks but can be brittle during intentional UX/schema changes.
- Tests that mutate fixture copies or generated files must clean up carefully. Some tests write into copied source trees, temporary directories, or selected fixture files and rely on cleanup callbacks, `try/finally`, or temporary directories.
- Platform-specific suffixes, linker class assumptions, RPATH behavior, Fortran module behavior, Rust tooling, Cython versions, Python sysconfig data, and pkg-config implementations can diverge across systems.
- Timing-sensitive rebuild tests depend on file mtimes; `mac_ci_delay()` exists because fast timestamp updates on macOS CI can otherwise make tests flaky.
- Tests inspect backend internals such as compile databases and `build.ninja`, so backend output format changes can require test updates even when user-visible behavior remains correct.
- Some tests intentionally call private or unstable internals, such as compiler underscore-prefix probes and `coredata.dat` pickle mutation, making them sensitive to internal refactors.

## Test And Build Signals

This source file is itself a test suite. Relevant validation signals include:

- Running the specific unittest class or selected methods from Meson's unittest harness should execute `AllPlatformTests`; many methods self-skip when the backend, OS, compiler, language, or external executable is unavailable.
- Passing signals include successful configure/build/test/install/dist invocations, expected skipped tests for unavailable optional tools, stable introspection JSON schemas, valid JUnit XML against `data/schema.xsd`, expected coverage files under `meson-logs`, no-op rebuild assertions, and correct install log/install-plan comparisons.
- Failure signals include `subprocess.CalledProcessError` where success is expected, unexpected success for intentionally invalid option/configuration tests, changed output text, missing generated files, mismatched target/source/dependency JSON, stale or changed coredata when no change is expected, wrong linker/compiler class detection, and backend-specific generated file mismatches.
- Because the file intentionally spans all platforms, a clean local run is not expected to exercise every branch. CI coverage across OSes, backends, compiler families, and optional tooling is the meaningful aggregate signal.
