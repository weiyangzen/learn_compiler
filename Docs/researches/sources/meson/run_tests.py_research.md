# Research: sources/meson/run_tests.py

## Purpose
Top-level Meson test-suite launcher. It detects the backend, configures common test environment variables, runs command tests, unit tests, project tests, or cross tests, and exposes helper functions reused by specialized test runners.

Source size: 16251 bytes. Parent fixture/directory: `sources/meson`.

## Important APIs/Data Structures
- Backend enum distinguishes ninja, Visual Studio, and Xcode execution models.
- FakeBuild, get_fake_options, get_fake_env, and get_convincing_fake_env_and_cc support unit tests that need minimal Meson environments.
- guess_backend, get_backend_commands, get_builddir_target_args, run_configure, and handle_meson_skip_test are shared helpers used by project and single-test runners.

## Control Flow
- Module import detects Ninja once and exports NINJA/NINJA_1_12_OR_NEWER for child test processes.
- main prints system information, parses backend/cross/failfast flags, normalizes CI environment quirks, and sequentially invokes command tests, unit tests, project tests, or cross tests.
- Configure helpers route either through in-process mesonmain.run or an external MESON_EXE while clearing Meson caches after in-process runs.

## Dependencies
- Imports Meson internals for compiler detection, package-config caches, tool detection, mtest, mlog, mesonmain, Environment, backend list, and version reporting.
- Uses subprocess, shutil, argparse, unittest.mock, pathlib, glob, and platform.

## Integration Points
- Entry point for full local/CI validation.
- run_project_tests.py imports backend/configure helpers from this file.
- run_unittests.py and run_single_test.py share backend and skip semantics through environment variables and helper imports.

## Risks
- Environment mutation is intentional but broad; incorrect NINJA, MESON_EXE, backend, or CI variables can alter child test behavior.
- In-process configure is faster but depends on complete cache clearing between runs.
- Visual Studio/Xcode target argument translation is backend-specific and easy to break.

## Test/Build Signals
- Successful `python run_tests.py` indicates command, unit, project, and optional cross-test orchestration is functional.
- Return code is accumulated from child test commands and can failfast after the first failure when requested.
