# Research: sources/meson/unittests/linuxcrosstests.py

## Purpose

`linuxcrosstests.py` contains Linux-host cross-compilation tests for Meson's ARM and MinGW flows. It validates that cross builds isolate build-machine environment flags, honor cross-file compiler arguments, choose cross defaults such as `libdir`, preserve project language standards, separate build/host pkg-config paths, run native tests in cross builds, and report missing executable wrappers correctly.

## Important APIs/Data Structures

- `BaseLinuxCrossTests(BasePlatformTests)`: shared cross-test base that sets `libdir = None` so Meson auto-detects cross libdir defaults.
- `should_run_cross_arm_tests()`: requires `arm-linux-gnueabihf-gcc` and skips on ARM hosts.
- `LinuxCrossArmTests`: uses `cross/ubuntu-armhf.txt` by default.
- `should_run_cross_mingw_tests()`: requires `x86_64-w64-mingw32-gcc` and skips Windows/Cygwin hosts.
- `LinuxCrossMingwTests`: uses `cross/linux-mingw-w64-64bit.txt` by default.
- Tests use `BasePlatformTests` helpers such as `init()`, `build()`, `run_tests()`, `wipe()`, `get_compdb()`, `introspect()`, `assertPathExists()`, and `assertPathDoesNotExist()`.

## Control Flow

Both concrete classes are guarded by `unittest.skipUnless()` so tests only run on Linux-like hosts with the relevant cross compiler. Each `setUp()` calls the base setup and installs the appropriate cross file path in `self.meson_cross_files`, which `BasePlatformTests.init()` passes as `--cross-file`.

ARM tests configure selected sample projects and inspect generated state. They verify host compile commands do not include build-machine `CFLAGS`, cross-file `c_args` can override always-added compiler args, cross `libdir` defaults to `lib`, command-line `--libdir` survives subproject evaluation, C standard options remain active in cross builds, build and host `pkg_config_path` options are accepted separately, and native tests can run in a cross build without creating their stamp file until `meson test`.

MinGW tests first verify a normal cross file can configure, build, and run tests. They then switch to a broken cross file with a missing exe wrapper and use in-process setup/test calls to assert exact `MesonException` messages for configure-time run requirements and test-time wrapper absence. A separate pkg-config path test mirrors the ARM option coverage for the MinGW cross file.

## Dependencies

The file depends on `os`, `shutil`, `unittest`, `platform`, Meson platform helpers `is_windows` and `is_cygwin`, and `MesonException`. It imports `BasePlatformTests` and helper decorators such as `skipIfNoPkgconfig` and `skipIfNoExecutable`.

## Integration Points

The tests integrate Meson's cross-file handling with generated compile databases, build option introspection, pkg-config path option plumbing for build and host machines, native-vs-cross test execution, and exe-wrapper error handling. They rely on cross files under `cross/` and test projects under the common and unit test directories exposed by `BasePlatformTests`.

## Risks

Most coverage is conditional on external cross compilers and, for one ARM test, `arm-linux-gnueabihf-pkg-config`; missing tools skip entire classes or methods. Exact exe-wrapper error strings include the build directory path, so message wording and path formatting changes can break tests. Cross-file behavior is backend- and platform-sensitive, while compile database checks are effectively Ninja-oriented through `BasePlatformTests.get_compdb()`. The tests do not cover running on ARM or Windows hosts because the skip predicates exclude those cases.

## Test/Build Signals

Signals include absence or presence of flags in `compile_commands.json`, successful cross build completion, introspected `libdir` values, exact Meson exceptions for missing exe wrappers, successful or skipped test runs, and filesystem stamp creation proving native test execution timing. The class-level skip predicates are also important signals about host cross-toolchain availability.
