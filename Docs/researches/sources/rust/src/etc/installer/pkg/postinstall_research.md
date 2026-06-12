# Research: sources/rust/src/etc/installer/pkg/postinstall

## Purpose

This shell script is a macOS package postinstall hook for Rust installers. It either runs the packaged `install.sh` with the selected destination prefix or, for the uninstall package id, invokes the installed `uninstall.sh`.

## Important APIs/Data Structures

- `source_dir="$(dirname "$0")"` points to the package script directory.
- `dest_dir="$2"` uses the installer-provided destination argument.
- `package_id="$INSTALL_PKG_SESSION_ID"` identifies which package session is running.
- The uninstall package id is `org.rust-lang.uninstall`.
- Install path is `"$source_dir/install.sh" --prefix="$dest_dir"`.
- Uninstall path is `"$dest_dir/lib/rustlib/uninstall.sh"`.

## Control Flow

The script initializes source directory, destination directory, and package id. It exits with status 1 if any are empty. If the package id matches the uninstall id, it requires the installed uninstall script to exist and then runs it with `sh`. Otherwise, it runs the installer payload's `install.sh` with `--prefix` set to the destination directory. The script exits 0 after the selected command returns successfully.

Because the script has no `set -e`, a failing `install.sh` or `uninstall.sh` does not automatically stop the script unless the shell command's exit status is explicitly handled; the final `exit 0` means failures from those child scripts can be masked.

## Dependencies

- POSIX `/bin/sh`.
- macOS installer environment passing the destination as `$2`.
- `INSTALL_PKG_SESSION_ID` environment variable.
- Package payload file `install.sh`.
- Existing installed file `lib/rustlib/uninstall.sh` for uninstall sessions.

## Integration Points

- Runs inside the macOS `.pkg` installer lifecycle.
- Connects Apple Installer metadata to Rust's cross-platform install/uninstall shell scripts.
- Uses the installer destination as Rust's installation prefix.

## Risks

- The final `exit 0` can report success even if `install.sh` fails.
- The script treats empty `dirname "$0"` as an error, but `dirname` usually returns at least `.`; this guard may not catch missing payloads.
- It assumes `$2` is the correct destination argument in the package environment.
- Uninstall behavior depends on an installed script under the destination prefix and exits with failure if it is absent.
- Package id comparison is exact, so metadata changes can accidentally route an uninstall package through installation.

## Test/Build Signals

- Package-level testing should run install and uninstall flows in a controlled destination prefix.
- Smoke tests can invoke the script with a fake `$2`, fake `INSTALL_PKG_SESSION_ID`, and stub `install.sh`/`uninstall.sh`.
- A useful regression test would assert that child script failures propagate, though the current file masks them.
