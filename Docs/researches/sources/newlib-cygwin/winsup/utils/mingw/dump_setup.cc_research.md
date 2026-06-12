# Research: sources/newlib-cygwin/winsup/utils/mingw/dump_setup.cc

## Purpose
`dump_setup.cc` implements the installed-package half of `cygcheck`: reading `/etc/setup/installed.db`, printing installed package versions, listing package file contents, finding which package owns a file, and optionally verifying whether listed files/directories still exist.

## Important APIs/Data Structures
- `fileparse` stores parsed package archive components: original tar name, package, version, tail, and kind (`src`/`patch`).
- `parse_filename` extracts package name/version/kind from setup archive names.
- `get_installed_packages` returns sorted `pkgver` entries shared through `cygcheck.h`.
- `dump_setup`, `package_list`, and `package_find` are externally called by `cygcheck.cc`.
- `simple_nt_stat` uses `NtQueryAttributesFile` to probe files using NT paths and transformed characters that Win32 ANSI APIs cannot represent.

## Control Flow
Package operations start by translating Cygwin paths through `cygpath`. `get_installed_packages` reads `installed.db`, parses up to binary/source tarball fields per package, filters by optional argv names, computes display widths, and sorts by package name. `dump_setup` prints package/version rows and optionally calls `check_package_files`. File checking opens `/etc/setup/<pkg>.lst.gz`, iterates entries through zlib, then validates directories, ordinary files, postinstall `.done` alternatives, and `.lnk` alternatives. `package_find` scans every installed package file list for requested paths with `/usr/bin` and `.exe` alias handling.

## Dependencies
The file uses zlib `gzopen`/`gzgets`/`gzclose`, Win32/NT native APIs, setup database files under `/etc/setup`, and `path.cc` for POSIX-to-Win32 path translation. It shares the `pkgver` type from `cygcheck.h`.

## Integration Points
`cygcheck.cc` dispatches `-c`, `-n`, `-f`, and `-l` to functions implemented here. The package-info mode in `cygcheck.cc` also calls `get_installed_packages` to compare installed releases with setup.ini releases.

## Risks
The parser assumes setup archive naming conventions and fixed-size `MAX_PATH` buffers. File verification depends on `.lst.gz` contents matching the installed filesystem and uses special alternatives for postinstall and symlinks. Missing zlib support disables file-list opening. The source snapshot shows duplicated `continue` and declaration lines, which may indicate a damaged or mechanically transformed source copy.

## Test/Build Signals
Source-visible build signals are the zlib include and the exported functions consumed by `cygcheck.cc`. Runtime signals include `cygcheck -c -d`, `cygcheck -c`, `cygcheck -n`, `cygcheck -l PACKAGE`, and `cygcheck -f /path/to/file`.
