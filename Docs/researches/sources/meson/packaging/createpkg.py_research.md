# Research: sources/meson/packaging/createpkg.py

## Purpose
This macOS release helper builds a signed-style package layout for Meson and Ninja using PyInstaller, `pkgbuild`, and `productbuild`.

## Important APIs/Data Structures
`PkgGenerator` stores package directory paths, install destinations under `/usr/local`, product metadata, Meson version, output file names, distribution XML name, and resource directory. Its methods are `build_dist()`, `build_package()`, `generate_distribution()`, and `remove_tempfiles()`.

## Control Flow
The main block verifies it is run from the Meson source root, upgrades user PyInstaller with pip3, constructs `PkgGenerator`, stages files, builds the package, and removes temporary files. `build_dist()` removes old staging, locates a unique PyInstaller binary under a hard-coded user path, runs PyInstaller, moves the generated Meson bundle into a versioned share directory, creates `/usr/local/bin`, copies and strips Ninja, and symlinks `meson` to the stashed bundle. `build_package()` runs `pkgbuild`, writes distribution XML, then runs `productbuild`. `generate_distribution()` builds installer UI/resource references and architecture options.

## Dependencies
Dependencies include Python's `subprocess`, `shutil`, `sys`, `os`, `glob`, `xml.etree.ElementTree`, `xml.dom.minidom`, and Meson's `coredata.version`. External dependencies include macOS packaging tools, PyInstaller at `/Users/jpakkane/Library/Python/*/bin/pyinstaller`, Ninja, `strip`, and package resources in `packaging/macpages`.

## Integration Points
The script consumes `meson.py`, Meson's package hook, Ninja on PATH, and macOS installer resource HTML. It outputs `meson.pkg` and `meson-<version>.pkg`, with installed files rooted under `/usr/local/share/meson-<version>` and `/usr/local/bin`.

## Risks
This is release-machine-specific due to the hard-coded PyInstaller path. It upgrades user PyInstaller at runtime. It strips the Ninja binary in staging, assumes a working symlink layout, and removes fixed temporary files at the end. The distribution XML sets package version to `0` instead of `self.version`, which may be intentional but affects installer metadata.

## Test/Build Signals
Signals include successful PyInstaller staging, presence of staged Meson and Ninja, valid `pkgbuild`/`productbuild` output, and installing the generated package on macOS followed by `meson --version` and a small project build.
