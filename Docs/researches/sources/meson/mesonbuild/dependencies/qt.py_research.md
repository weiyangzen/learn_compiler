# Research: sources/meson/mesonbuild/dependencies/qt.py

## Purpose

`qt.py` implements dependency detection for Qt 4, Qt 5, and Qt 6. It supports pkg-config and qmake/config-tool discovery, private headers, macOS framework layouts, host tool directories, Android library suffixes, and Windows entry-point libraries.

## Important APIs/Data Structures

- `_qt_get_private_includes()` derives private-header directories for Qt 5/6 modules.
- `get_qmake_host_bins()` and `get_qmake_host_libexecs()` normalize qmake query variables for host tools.
- `_get_modules_lib_suffix()` computes platform/debug/Android suffixes for Qt module libraries.
- `_QtBase` holds shared requested modules, Qt version naming, `main` handling, common defines, and `qtmain`/entry-point linking helpers.
- `QtPkgConfigDependency` and `QmakeQtDependency` implement pkg-config and qmake paths.
- `QtExtraFrameworkDependency` extends framework detection for Qt framework compile args.
- Version-specific classes customize private headers, host tool variables, and Qt 6 entry-point naming.

## Control Flow

All Qt dependencies require a non-empty `modules` list. The pkg-config path always starts with `QtCore` or `Qt<version>Core` so common variables are available, clears Core args if Core was not requested, then resolves each requested module as a subdependency. If private headers are requested, it finds module include directories from pkg-config variables, with a Darwin framework include fallback, and appends computed private include paths. On Windows with `main: true`, it detects whether debug QtCore is linked and adds `qtmain`, `qtmaind`, or Qt 6 entry-point libraries. It then records host binary and libexec directories and adds `QT_DEBUG` or `QT_NO_DEBUG`.

The qmake path constrains the requested major version, queries `qmake -query`, and prefers framework detection on macOS except iOS/tvOS specs. Framework detection builds `QtExtraFrameworkDependency` for each module. The non-framework path adds top-level and per-module include directories, module-specific `QT_*_LIB` defines, optional private includes, library files found through the C-like compiler, and Windows entry-point libraries when requested.

Factories register `qt4`, `qt5`, and `qt6` with pkg-config then config-tool candidates. Qt 6 pkg-config additionally requires a usable `libexecdir`, because tool support depends on it.

## Dependencies

The module depends on Meson's pkg-config, config-tool, framework, and dependency factory infrastructure; compiler library lookup; machine information; buildtype and `b_vscrt` options; qmake output; filesystem checks; and Meson version comparison.

## Integration Points

The dependency resolver uses the registered factories for `dependency('qt5', modules: [...])` and related names. Qt module compilers and generators rely on `bindir` and `libexecdir` discovered here. Build targets consume common defines, module defines, include paths, framework args, entry-point link args, and module libraries.

## Risks

Qt installations differ substantially by package manager and platform. Private-header paths may not match the Qt version, requiring directory fallback that can choose the latest three-part directory. qmake framework detection is host-Darwin oriented and excludes some Apple targets. Qt 6 pkg-config detection is rejected when libexecdir is missing, even if libraries are usable. Windows debug detection scans existing link args and can misclassify unusual names. Android suffix mapping warns on unknown architectures and may fail to find module libraries.

## Test/Build Signals

Signals include Qt 4/5/6 pkg-config and qmake lookup, modules with and without Core, private header inclusion, Homebrew/macOS framework layouts, Qt 6 libexecdir rejection, Windows `main: true` entry-point linking for debug and release, Android suffixes, and qmake `-query` parsing. Build tests should compile code from requested modules and run Qt generator discovery through `bindir`/`libexecdir`.
