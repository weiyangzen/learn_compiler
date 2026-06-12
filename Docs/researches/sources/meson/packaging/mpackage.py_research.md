# Research: sources/meson/packaging/mpackage.py

## Purpose
This private Debian release helper converts a Meson release tarball into Debian packaging artifacts, builds the package in pbuilder, installs it, runs smoke tests, and signs the release tarball.

## Important APIs/Data Structures
The script has no functions or classes. Top-level variables include `packdir`, `relfile`, discovered release archive paths, version strings, Debian original tarball names, output directory paths, and environment overrides for `dch`.

## Control Flow
It asserts it is run from `/home/jpakkane`, locates exactly one `meson/dist/*.tar.gz`, scans the archive for Python bytecode/cache files, derives version and Debian changelog version handling release candidates specially, appends the version to a local release ledger, creates/extracts package output if needed, copies the previous release's `debian/` directory, runs `dch`, writes the release ledger, builds a source package with `debuild -S`, clears pbuilder results, builds in pbuilder, installs the produced `.deb`, runs native and cross smoke tests in a `smoke` project, removes the installed Meson package, copies and signs the tarball.

## Dependencies
Dependencies include Python's `os`, `sys`, `subprocess`, `re`, `shutil`, `tarfile`, `glob`, and `pathlib`. External dependencies include Debian packaging tools (`dch`, `debuild`, `pbuilder`, `dpkg`, `apt-get`), `sudo`, `meson`, `ninja`, `gpg`, `/usr/share/meson/debcrossgen`, and a private directory layout.

## Integration Points
It consumes release artifacts from `meson/dist`, previous Debian packaging under `mesonpackaging/<prev>/`, a `mesonpackaging/releases` ledger, and a local `smoke` project. It validates that the installed Debian package can configure, test, reconfigure, and cross-configure a smoke project.

## Risks
This is intentionally private-machine automation with hard-coded paths and destructive shell commands. It uses `sudo rm -rf` for pbuilder results, installs/removes system packages, appends to a release ledger, and assumes a specific previous-version directory structure. The `subprocess.call(..., shell=True)` and glob-based package install are operationally risky if run outside the expected environment.

## Test/Build Signals
Signals are successful source package build, pbuilder build log, successful `dpkg -i`, native `meson setup`/`ninja test`/`ninja reconfigure`, cross setup/test using `debcrossgen`, package removal, and GPG detached signature creation.
