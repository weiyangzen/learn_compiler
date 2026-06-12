# Research: sources/meson/unittests/helpers.py

## Purpose

`helpers.py` provides reusable decorators and utility functions for Meson's unittest suite. It centralizes conditional skips for compiler capabilities, languages, pkg-config, external tools, and environment variables, plus binary inspection helpers for ELF and Java archive metadata, path filtering, temporary working-directory changes, and CI-specific expected failures.

## Important APIs/Data Structures

- `IS_CI`: true unless `MESON_CI_JOBNAME` is `thirdparty`; used to decide whether missing tools should skip locally or fail CI by not skipping.
- `_CompilerSkip`: caches detected compilers from a fake environment and provides `require_base_opt()` and `require_language()`.
- Public compiler decorators: `skip_if_not_base_option` and `skip_if_not_language`.
- `_PkgConfigSkip`: discovers `pkg-config`/`pkgconf`, caches dependency existence checks, and provides `require_pkgconf()` and `require_dep()`.
- Public pkg-config decorators: `skipIfNoPkgconfig` and `skipIfNoPkgconfigDep`.
- `_ExecutableHelper`: caches `shutil.which()` results and provides `require_cmake()` and `require_executable()`.
- Public executable decorators: `skip_if_no_cmake` and `skipIfNoExecutable`.
- Utility functions: `skip_if_env_set()`, `is_tarball()`, `chdir()`, `get_dynamic_section_entry()`, `get_soname()`, `get_rpath()`, `get_classpath()`, `get_path_without_cmd()`, and `xfail_if_jobname()`.

## Control Flow

Compiler and executable skip helpers use small cache objects to avoid repeated detection. Decorator factories wrap test functions and raise `unittest.SkipTest` when prerequisites are unavailable, except for selected CI paths where the original test is returned so missing CI dependencies become real failures.

`skip_if_env_set()` wraps a test, skips locally when a named environment variable is set, and otherwise temporarily removes that variable while running the test. `chdir()` saves and restores the current directory around a block.

ELF inspection helpers call `readelf -d`, parse dynamic section entries with regexes, skip on non-ELF platforms or missing `readelf`, and normalize RPATH by filtering Nix store entries. `get_classpath()` opens a JAR/ZIP manifest, handles continuation lines, lowercases manifest keys, and returns the `Class-Path` value. `get_path_without_cmd()` repeatedly removes directories containing a named command from a PATH string. `xfail_if_jobname()` returns `unittest.expectedFailure` only for a matching CI job name.

## Dependencies

The file uses standard modules `subprocess`, `os`, `shutil`, `unittest`, `functools`, `re`, `typing`, `zipfile`, `pathlib.Path`, `contextmanager`, and `unittest.mock`. Meson dependencies include `compiler_from_language`, `MachineChoice`, platform helpers, `OrderedSet`, `EnvironmentException`, `OptionKey`, and `get_fake_env` from `run_tests`.

## Integration Points

Other unittest modules import these helpers to make tests conditional on host capabilities without duplicating detection logic. The helper decorators integrate with unittest skip/expected-failure semantics, Meson's fake environment and compiler detection, pkg-config command-line discovery, platform-specific binary inspection tools, and PATH manipulation needed by tests that simulate missing commands.

## Risks

CI behavior intentionally differs from local behavior for pkg-config and CMake: missing tools may not skip on CI, which can expose CI setup issues but surprise developers. `_PkgConfigSkip._has_dep()` assumes `self.pkgconf` is callable when invoked; callers should pass through `require_pkgconf()` or `require_dep()` wrappers. ELF helpers are unavailable on macOS/Cygwin and skip when `readelf` is missing. `get_classpath()` assumes the archive contains `META-INF/MANIFEST.MF` and that every parsed manifest line contains a colon after continuation handling.

## Test/Build Signals

The helpers produce skip signals, expected-failure decoration, and parsed binary metadata signals such as SONAME, RPATH/RUNPATH, and JAR classpath. They do not define tests themselves, but they directly influence whether platform, dependency, and toolchain tests execute or skip.
