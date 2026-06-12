# Research: sources/newlib-cygwin/winsup/utils/mingw/cygcheck.cc

## Purpose
`cygcheck.cc` implements the MinGW-built `cygcheck` diagnostic utility. It checks executable and DLL dependency resolution, dumps Cygwin system diagnostics, scans selected registry state, verifies/list/finds installed packages, queries available package metadata, and runs a console keyboard event checker. It deliberately loads `cygwin1.dll` dynamically when available so this Windows executable can borrow Cygwin argv/env and selected `cygwin_internal` services without being a normal Cygwin program.

## Important APIs/Data Structures
- Global command flags (`verbose`, `registry`, `sysinfo`, `check_setup`, `find_package`, `info_packages`, `search_packages`, etc.) drive mutually exclusive modes selected by `main`.
- `pathlike` stores a directory plus an `issys` marker and provides `check_existence` for PATH/DLL search diagnostics.
- `Did` tracks recursive DLL dependency traversal states: new, active, inactive.
- PE parsing structures `Section`, `ExpDirectory`, and `ImpDirectory` support export/import table inspection.
- `RegInfo` records registry recursion context for pretty key printing.
- Package metadata structures `vers_info` and `ini_package_info` represent setup.ini package blocks and current/previous/test releases.
- External functions from `dump_setup.cc` (`dump_setup`, `package_find`, `package_list`) and from `bloda.cc` (`dump_dodgy_apps`) are integration points.

## Control Flow
`main` first calls `load_cygwin` to import Cygwin argv/env and `cygwin_internal` if possible, then parses options with `getopt_long`. It validates incompatible modes, handles immediate actions (`check_keys`, orphaned registry key deletion, online grep/info/search), initializes search paths, and either performs package checks, package lookup/listing, executable dependency checks, or system diagnostics. Executable checking uses `find_app_on_path`, `track_down`, `dll_info`, and recursive import table traversal. System diagnostics gather OS, PATH, identity, environment, registry, drive, mount, common executable, Cygwin DLL, BLODA, and service information.

## Dependencies
The file depends on Win32 APIs for files, registry, console input, WinInet, OS/version, drive information, and PE handles. It uses `shlwapi` `PathMatchSpecA` for glob matching, zlib/package helpers through `dump_setup.cc`, `path.cc` for `cygpath`, mount enumeration, symlink and PE magic helpers, and `wide_path.h` for Unicode path opening.

## Integration Points
`cygcheck` is built from `cygcheck.cc`, `dump_setup.cc`, `bloda.cc`, and `../path.cc`. It shares the `pkgver` contract through `cygcheck.h`. It calls `cygwin_internal` operations for argv/env, package/system information support, and installation path discovery. Its system report consumes `setmntent`/`getmntent` implemented by the MinGW `path.cc` compatibility layer.

## Risks
Several code paths use fixed-size buffers and manual string manipulation around PATH entries, package URLs, registry values, and PE table parsing. Recursive DLL traversal depends on PE offsets being valid and can misreport malformed binaries. Online package functions require network access and cache setup.ini in system or user locations. Registry scanning/deletion can require privileges. The source snapshot includes duplicated statements in a few places, suggesting generated or merge artifacts that should be reviewed before build changes.

## Test/Build Signals
Source-visible build signals are the includes for zlib, WinInet, Shlwapi, Windows/NT headers, Cygwin version headers, and local `path`/package helpers. Runtime smoke tests include `cygcheck -V`, `cygcheck PROGRAM`, `cygcheck -c -d`, `cygcheck -f FILE`, `cygcheck -l PACKAGE`, and `cygcheck -s`. Network-dependent paths are `cygcheck -p`, `cygcheck -e`, and `cygcheck -i`.
