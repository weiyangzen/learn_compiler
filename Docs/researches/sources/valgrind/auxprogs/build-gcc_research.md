# Research: sources/valgrind/auxprogs/build-gcc

## Purpose

`build-gcc` is a simple shell script for building and installing GCC natively, including GCC prerequisites. It is a developer utility for creating a local compiler toolchain.

## Important APIs and Data Structures

- Configurable variables: `BUILD_DIR`, `INSTALL_DIR`, `GCC_VERSION`, `LANGUAGES`, and `MULTILIB`.
- The script downloads `gcc-$GCC_VERSION.tar.bz2`, runs `contrib/download_prerequisites`, configures with `--disable-bootstrap`, builds, installs, and saves configure/make/install logs.

## Control Flow

With `set -e`, any failing command aborts. The script creates and enters the build directory, downloads the tarball, removes/recreates source and object directories, configures GCC into `objdir`, runs `make -s`, runs `make -s install`, moves logs to the build root, and prints completion.

## Dependencies

It depends on `/bin/sh`, `wget`, `tar`, network access to GNU FTP, shell utilities, a working native build environment, and the prerequisites downloaded by GCC's helper script.

## Integration Points

The resulting compiler under `INSTALL_DIR` can be used to build Valgrind or compare builds with known GCC versions. The generated logs can feed tools such as `compare-build-logs`.

## Risks

The default GCC version is old (`5.1.0`) and the FTP URL may be unavailable in modern environments. The script writes to `/tmp/build-gcc` and `/tmp/install`, removes subdirectories under the build dir, and redirects stdout/stderr in a way that may hide progress. `LANGUAGES` is misspelled relative to ordinary English but used consistently as the configure argument source.

## Test and Build Signals

Signals include downloaded tarball, successful prerequisite download, `gcc-config.log`, `gcc-make.log`, `gcc-install.log`, and installed compiler binaries under `INSTALL_DIR`.
