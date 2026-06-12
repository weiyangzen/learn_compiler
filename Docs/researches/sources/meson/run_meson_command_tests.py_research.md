# Research: sources/meson/run_meson_command_tests.py

## Purpose
This unittest module verifies that Meson records and reinvokes its command correctly across uninstalled, installed, module, wrapper, zipapp, and `runpython` invocation styles.

## Important APIs/Data Structures
Helper functions are `needs_debian_path_hack()`, `get_pypath()`, `get_pybindir()`, and `has_python_module()`. `CommandTests` is a `unittest.TestCase` with `setUp()`, `tearDown()`, `_run()`, `assertMesonCommandIs()`, and tests for uninstalled Meson, installed Meson, Windows executable placeholder, zipapp, and runpython behavior. Global `scheme` adapts sysconfig paths for older Debian-patched setuptools.

## Control Flow
`setUp()` snapshots environment and cwd, sets `MESON_COMMAND_TESTS`, creates a tempdir, and points at the trivial test project. `_run()` executes commands with captured stdout and a five-minute timeout, printing output and raising on nonzero return. Uninstalled tests run Meson via absolute path, relative `./meson.py`, and a symlink on PATH. Installed tests install Meson into a temporary prefix using `gpep517`, pip, or legacy setup.py, then run it through PATH, absolute path, `python -m mesonbuild.mesonmain`, and a shell wrapper. Zipapp tests build an archive with `packaging/create_zipapp.py` and run `--help`. Runpython tests compare raw Python output with `meson.py runpython`.

## Dependencies
Dependencies include `os`, `tempfile`, `unittest`, `subprocess`, `zipapp`, `sysconfig`, `pathlib.Path`, and Meson utilities `windows_proof_rmtree`, `python_command`, `is_windows`, and `coredata.version`. Optional packaging modules are `gpep517` and `pip`.

## Integration Points
The tests directly validate `set_meson_command()` behavior from `universal.py`, Meson's installed entry points, `mesonbuild.mesonmain`, `packaging/create_zipapp.py`, and `runpython` command dispatch. They use `test cases/common/1 trivial` as the fixture project.

## Risks
The install path calculations vary by Python distribution and Debian patches. Tests mutate `PATH`, `PYTHONPATH`, current directory, and environment, so cleanup must be reliable. Symlink and shell-wrapper scenarios are skipped on Windows. Legacy setup.py fallback requires importlib metadata path repair. The test creates a temporary `foo.py` in the source root and relies on cleanup.

## Test/Build Signals
The primary signal is `unittest.main()` success. Sub-signals include first-line `meson_command is ...` output from setup runs, successful temp-prefix install, successful zipapp `--help`, and identical Python versus `meson runpython` output.
