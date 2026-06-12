# Research: sources/meson/unittests/baseplatformtests.py

## Purpose

`baseplatformtests.py` defines `BasePlatformTests`, the shared unittest base class for Meson integration-style unit tests that need to configure projects, invoke a backend, build, test, install, introspect, and inspect generated artifacts. It centralizes platform-aware temporary build directory management, Meson command construction, backend command selection, environment patching, command execution, Meson log access, compile database parsing, and common assertions about paths and no-op rebuilds.

## Important APIs/Data Structures

- `BasePlatformTests(TestCase)`: the reusable test harness. Class attributes such as `prefix`, `libdir`, `backend_name`, `backend`, command arrays, and test case directory paths are initialized in `setUpClass`.
- `CompDbEntry` and `CompDB`: type-checking-only structures describing `compile_commands.json` entries with `directory`, `command`, `file`, and `output`.
- Build lifecycle helpers: `init()`, `build()`, `clean()`, `run_tests()`, `install()`, `uninstall()`, `run_target()`, `setconf()`, `wipe()`, and `copy_srcdir()`.
- Inspection helpers: `get_compdb()`, `get_meson_log_raw()`, `get_meson_log()`, `get_meson_log_compiler_checks()`, `get_meson_log_sanitychecks()`, `introspect()`, and `introspect_directory()`.
- Assertion helpers: `assertPathEqual()`, `assertPathListEqual()`, `assertPathBasenameEqual()`, `assertReconfiguredBuildIsNoop()`, `assertBuildIsNoop()`, `assertRebuiltTarget()`, `assertBuildRelinkedOnlyTarget()`, `assertPathExists()`, `assertPathDoesNotExist()`, and `assertLength()`.
- `get_target_from_filename()` normalizes linked output filenames to logical target names by stripping extensions and common library prefixes.

## Control Flow

`setUpClass()` discovers the Meson source root from the file location, selects a backend from `MESON_UNIT_TEST_BACKEND`, builds command templates from `run_tests`, records standard test case directories, patches the process environment, and chooses a temporary-directory factory with Windows and Cygwin-specific behavior. Per-test `setUp()` resets native and cross file lists and creates a fresh build directory via `new_builddir()`.

`init()` is the main setup path. It validates the source directory, normalizes extra arguments, appends default prefix/libdir/native/cross options, and runs either an in-process Meson setup or the external `meson setup` command. It handles project-requested skips, optionally tolerates expected setup failures, prints Meson logs on unexpected failures, and explicitly shuts down Meson's logger after in-process runs to avoid Windows file locking.

Build and test operations delegate to `_run()`, which executes commands with a five-minute timeout, prints command/stdout/stderr, merges or separates stderr based on the caller, applies optional environment overrides, converts nonzero return codes into skips when Meson requested a skip, and otherwise raises `CalledProcessError`. Introspection uses `subprocess.check_output()` and JSON decoding.

The no-op/rebuild assertions branch by backend. Ninja checks for stable output markers and link lines; Visual Studio checks compiler/linker sections and regexes; Xcode paths are skipped because the file explicitly marks those cases unsupported.

## Dependencies

The file depends on Python standard modules for JSON, IO, filesystem, regex, subprocess, temp directories, typing, and unittest mocking/skipping. Meson dependencies include logging, depfile, dependency factories, compilers, envconfig, environment, coredata, GNOME/pkgconfig modules, and `mesonlib` helpers such as `join_args`, `split_args`, `windows_proof_rmtree`, `python_command`, and platform detection helpers. It imports backend and in-process runner utilities from `run_tests`.

## Integration Points

Subclasses in platform-specific test files inherit this harness and use its standard source directory attributes, setup/build/test helpers, compile database access, and path assertions. The class integrates directly with Meson's CLI contract, backend abstraction from `run_tests`, generated build directories, `meson-logs/meson-log.txt`, `compile_commands.json`, install `DESTDIR`, and `meson introspect` JSON output. It also integrates with unittest cleanup by scheduling build directory removal or symlink unlinking whenever `change_builddir()` is called.

## Risks

The helpers assume backend output formats are stable enough to assert against; Ninja and Visual Studio output changes can break no-op and relink assertions. `get_compdb()` has Ninja-only behavior and special response-file expansion, so tests depending on it are backend-sensitive. In-process setup mutates global Meson logger state and process environment, making cleanup correctness important. `install()` mutates `override_envvars` when a mapping is supplied, which can surprise callers reusing the same dictionary. `_run()` has a fixed timeout, so slow CI or hanging processes are reported as failures without deeper diagnosis.

## Test/Build Signals

This file is not primarily a test suite itself; it supplies the signals consumed by other tests. Strong signals include successful `meson setup`, backend build/test/install command completion, valid JSON from introspection and compile database files, Meson log command extraction, and backend-specific no-op/rebuild output. Failures are surfaced as unittest failures, skips, `CalledProcessError`, `RuntimeError`, or `SkipTest` depending on context.
