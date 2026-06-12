# Research: sources/ninja/misc/packaging/rpmbuild.sh

## Purpose

`rpmbuild.sh` automates building Ninja RPM packages from the current Git checkout. It creates a source tarball, materializes an RPM spec with version/release values, appends Git history as a changelog, invokes `rpmbuild`, and removes its temporary RPM top directory.

## Important APIs/Data Structures

- `GITROOT` is discovered with `git rev-parse --show-toplevel`.
- `VER` is fixed at `1.0`; `REL` uses the short Git commit plus `git`.
- `RPMTOPDIR` points to `rpm-build` under the repository root.
- `git archive`, `sed`, `git log`, and `rpmbuild` form the packaging pipeline.

## Control Flow

The script changes to the repository root, computes version and release strings, creates `SOURCES` and `SPECS`, archives `HEAD` into a tarball with an RPM-friendly prefix, substitutes version and release placeholders in `misc/packaging/ninja.spec`, appends formatted Git log entries to the spec changelog, and calls `rpmbuild -ba` with custom output directories and RPM filename formatting. On success it deletes the temporary topdir and prints `Done`.

## Dependencies

It depends on Bash, Git, GNU `sed` with `-r`, gzip, RPM build tooling, and the spec template. The spec itself pulls in build dependencies such as `asciidoc`.

## Integration Points

This script is the operational companion to `ninja.spec`. It packages the exact current `HEAD`, so generated RPMs correspond to the repository state rather than an externally downloaded source archive.

## Risks

`VER=1.0` is static and can drift from actual Ninja releases. The script does not set `bash -e`, but relies on the `rpmbuild ... && rm ... && echo Done` chain only at the end; earlier failures can still cascade into confusing output. GNU-specific `sed -r` may not work on all platforms. Existing `rpm-build` content may be reused unless overwritten.

## Test/Build Signals

Run `bash sources/ninja/misc/packaging/rpmbuild.sh` in a clean Git checkout with RPM tooling. Success prints the chosen version/release, creates RPM artifacts in the repository root, removes `rpm-build`, and package queries should show changelog entries derived from Git history.
