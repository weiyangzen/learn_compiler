# Research: sources/meson/unittests/linuxliketests.py

## Purpose
This file defines `LinuxlikeTests`, a large Unix-oriented Meson unittest suite that runs on Linux, macOS, BSD-like systems, and similar non-Windows platforms. It validates behavior that ordinary Meson test cases cannot easily assert from inside a build definition, especially generated shared-library metadata, pkg-config output, rpath handling, compiler/linker flag ordering, install modes, cross/native option boundaries, and platform-specific tool integration.

## Important APIs/Data Structures
- `_prepend_pkg_config_path(path)` prepends a path to `PKG_CONFIG_PATH` using `os.pathsep`.
- `_clang_at_least(compiler, minver, apple_minver)` normalizes version checks across upstream Clang and Apple Clang compiler classes.
- `LinuxlikeTests(BasePlatformTests)` uses test harness methods such as `init()`, `build()`, `install()`, `setconf()`, `introspect()`, `_run()`, `get_compdb()`, and path assertions from `.helpers`.
- Meson APIs under test include `PkgConfigDependency`, `PkgConfigCLI`, compiler detection helpers, `OptionKey`, `MachineChoice`, and platform predicates from `mesonbuild.mesonlib`.
- The suite frequently uses generated build artifacts as data structures: `compile_commands.json`, `intro-*.json`, generated `.pc` files, installed file trees, rpath/soname information, and build definitions emitted by Meson.

## Control Flow
The class is guarded by `@skipUnless(not is_windows(), "requires something Unix-like")`. Each test sets up a specific fixture directory, runs Meson configure/build/install commands through `BasePlatformTests`, and then inspects external artifacts or command output. Several helpers centralize repeated flows: `_test_soname_impl()` handles shared-library soname checks across install and non-install modes; `_test_stds_impl()` drives language-standard option checks; `_check_ld()` tests linker-selection environment variables; `install_subdir_invalid_symlinks()` covers symlink install cases; and `do_one_test_with_nativefile()` supports CMake multilib native-file tests.

Tests are highly scenario based. For example, pkg-config tests configure fixture projects, point pkg-config environment variables at generated private directories, instantiate `PkgConfigDependency`, and compare versions, link args, variables, duplicate path handling, and generated file formatting. Rpath tests build binaries/libraries and inspect rpath ordering or absence. Install-mode tests install files and then compare mode bits, owner/group behavior, umask behavior, and symlink handling. Compiler/linker tests read compile databases or generated Ninja state to assert flags, standards, sanitizer handling, deterministic dependency order, and linker backend selection.

## Dependencies
The file depends on Python standard modules including `os`, `subprocess`, `tempfile`, `textwrap`, `shutil`, `hashlib`, `glob`, `pathlib`, `stat`, and `unittest.mock`. It depends heavily on Meson internals: compiler classes, dependency factories, pkg-config modules, environment/config modules, options, and platform helpers. It also depends on the unittest harness in `run_tests`, `.baseplatformtests`, and `.helpers`.

External tools are conditionally required by individual tests, including `pkg-config`, `readelf`-style soname helpers, compilers for C/C++/Rust/Vala/C#/Fortran/D/ObjC/ObjC++, linkers such as `ld.gold`, CMake/pkg-config tools, and platform utilities. Decorators such as `skipIfNoPkgconfig`, `skipIfNoExecutable`, `skip_if_not_language`, and `skip_if_not_base_option` make these dependencies explicit.

## Integration Points
This suite integrates Meson's command-line frontend, build backends, dependency detection, compiler abstraction layer, pkg-config generation, install logic, introspection JSON, wrap/file URL handling, and cross/native machine option semantics. It is an end-to-end regression layer rather than a pure unit suite: most assertions happen after real configure/build/install commands have produced artifacts.

It also links multiple Meson subsystems together. Generated pkg-config metadata is validated both through Meson dependency objects and external pkg-config invocations. Compiler options are validated through compile command output. Install behavior is checked through actual filesystem metadata. Cross-file behavior and machine identities are tested by writing temporary native/cross files and exercising the normal setup path.

## Risks
- The suite is sensitive to host platform, installed tools, compiler versions, and filesystem semantics; skips reduce noise but also mean coverage varies across machines.
- Some tests inspect command strings or generated files where backend formatting changes can cause brittle failures even when behavior is equivalent.
- Environment variables such as `PKG_CONFIG_PATH`, `PKG_CONFIG_LIBDIR`, `CFLAGS`, `LDFLAGS`, and linker selectors are intentionally mutated; missing cleanup or unmocked state could leak between tests.
- File mode, rpath, soname, and symlink assertions depend on Unix semantics and can diverge across Linux, macOS, BSD, Cygwin-like environments, or restricted CI filesystems.
- Because this file spans many Meson subsystems, a failure often identifies an integration boundary but may not immediately reveal the responsible implementation module.

## Test/Build Signals
The file itself is a test signal for Unix-like Meson behavior. Passing tests indicate that generated libraries carry expected sonames, pkg-config metadata remains consumable, rpaths and link flags are stable, install modes are honored, compiler options propagate correctly, dependency ordering is deterministic, and cross/native option handling remains coherent. Failures usually surface as assertion mismatches in generated artifacts, `subprocess.CalledProcessError`, missing external tools, or skipped tests when language/tool prerequisites are absent.
