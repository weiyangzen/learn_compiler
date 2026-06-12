# Research: sources/meson/unittests/platformagnostictests.py

## Purpose
This file defines `PlatformAgnosticTests`, a broad Meson unittest suite for behavior that is not tied to one specific platform but is not necessarily run everywhere in CI. It covers setup/reconfigure behavior, option validation, formatter configuration, WrapDB update behavior, backend switching, package cache handling, startup module counts, `meson init`, and assorted regression cases.

## Important APIs/Data Structures
- `PlatformAgnosticTests(BasePlatformTests)` uses the Meson test harness for configure/build/install/test commands.
- Meson internals under test include `OptionStore`, `OptionInterpreter`, `OptionException`, `Formatter`, `match_path`, `EnvironmentVariables`, `ExecutableSerialisation`, and `MesonException`.
- The suite reads and writes fixture files such as `meson_options.txt`, `meson.options`, `.editorconfig`, generated introspection JSON, and startup profiling JSON.
- Helper methods include `check_connectivity()`, which skips WrapDB tests when network access is unavailable.

## Control Flow
The class is skipped on slower non-Linux CI platforms. Individual tests configure fixture projects or create temporary projects, mutate project option files, rerun setup/configure commands, and assert command output or persisted option values. Some tests work entirely in memory or temporary files, such as invalid option declarations and formatter configuration checks. Others run full Meson commands, including `meson wrap update-db`, `meson install`, `meson test`, `meson init`, and internal module/profiling commands.

Notable flows include validating directory setup and wipe/reconfigure semantics, confirming unknown option diagnostics, changing option constraints between configure calls, switching from `meson_options.txt` to `meson.options`, measuring loaded Python module sets for startup performance, and checking `meson init` source selection in empty or partially populated directories.

## Dependencies
The file depends on standard modules including `json`, `os`, `pickle`, `subprocess`, `tempfile`, `textwrap`, `shutil`, and `pathlib`. It imports Meson internals for executable serialization, formatting, option interpretation, and option storage. It also depends on the base test harness and helper decorators/constants such as `IS_CI`, `skip_if_not_language`, and `Backend`.

Some tests depend on internet connectivity to `wrapdb.mesonbuild.com`, Java toolchain availability, Vala support, or backend support for introspection data. Many fixture directories under Meson's test case tree are referenced by path.

## Integration Points
This suite touches Meson's user-facing command-line workflows: setup, reconfigure, configure, install, test, wrap, and init. It also validates internal tools exposed through `meson --internal`, formatter/editorconfig behavior, option parsing, and dependency fallback behavior. It is an integration layer between low-level option and formatting APIs and visible CLI behavior.

## Risks
- Network-dependent WrapDB coverage can be skipped or flaky depending on connectivity.
- Startup module count tests are intentionally strict and will fail when imports change, even if behavior still works; they are performance regression sentinels.
- Tests that mutate fixture copies depend on correct copying and cleanup to avoid polluting source fixtures.
- Backend-specific behavior is guarded but still sensitive to the active backend.
- Formatter and `.editorconfig` parsing cases can be brittle around exact exception behavior and config validation rules.

## Test/Build Signals
Passing tests show that Meson rejects invalid option names/values, handles reconfigure and setup edge cases, keeps backend changes read-only except through wipe, preserves install/test behavior with the `none` backend, detects changed option files, formats code/config consistently, initializes sample projects correctly, honors package cache environment variables, and avoids unnecessary startup imports. Failures usually point to CLI regression, option lifecycle bugs, formatter/parser changes, or environment/tooling assumptions.
