# Research: sources/meson/mesonbuild/modules/external_project.py

## Purpose

`external_project.py` implements Meson's unstable `external_project` module for configuring, building, installing, and depending on non-Meson projects such as Autotools or Waf projects from a Meson build.

## Important APIs and Data Structures

- `ExternalProject` is a `NewExtensionModule` representing one imported external project and exposing `dependency()`.
- `ExternalProjectModule` registers `add_project()` and contributes development environment paths during `postconf_hook()`.
- Constructor state includes source/build/install directories, prefix/libdir/bindir/includedir options, configure command/options, cross options, user environment, and generated targets.
- `_create_targets()` produces a stamp `CustomTarget` plus an `InstallDir` that installs the staged `dist` tree.
- `dependency_method()` returns an `InternalDependency` with include and library search flags against the staged install tree.

## Control Flow

`add_project()` constructs `ExternalProject`, which computes paths, converts Cygwin/MSYS-style prefixes when needed, runs `_configure()`, and creates build/install targets. `_configure()` handles Waf specially or treats the command as a configure script in the source directory. It ensures default `--prefix`, `--libdir`, and `--bindir` configure options are present, formats `@PREFIX@`, `@LIBDIR@`, `@BINDIR@`, and cross-build `@HOST@` variables, builds environment variables from Meson compiler/linker options, merges user env, sets up pkg-config paths for uninstalled dependencies, creates the build directory, and runs configure immediately.

The generated build target invokes Meson's internal `externalproject` command with source, build, install, log, and make information. `dependency()` points consumers at the staged include/lib directories and depends on the external project stamp target.

## Dependencies

The module depends on Meson build targets/install data, compiler environment mappings, pkg-config environment setup, option storage, `mlog`, subprocess execution, shell quoting, feature tracking, and interpreter keyword validation for environment and target dependencies.

## Integration Points

It integrates external build systems into Meson's build graph through a `CustomTarget` and install directory. It integrates with Meson's development environment by appending staged lib/bin paths in `postconf_hook()`. It also uses Meson's compiler settings to seed `CC`, `CFLAGS`, `CXXFLAGS`, and `LDFLAGS` for configure scripts.

## Risks

Configure runs at Meson configure time, so slow or flaky external configure scripts affect project configuration rather than build execution. Environment synthesis intentionally avoids setting `LD`, which may matter for some projects. Prefix rewriting and `DESTDIR` handling are platform-sensitive. Dependency output assumes conventional `-L<libdir> -l<name>` linkage and cannot express unusual library names or generated pkg-config metadata. Default configure options mutate `self.configure_options`.

## Test and Build Signals

Tests should cover Autotools-like and Waf flows, default configure option insertion, cross `--host` replacement, missing replacement variable errors, verbose versus logged failure behavior, staged install directory creation, `dependency(subdir:)` include paths, extra target dependencies, and development environment path injection.
