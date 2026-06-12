# Research: sources/rust/src/ci/docker/scripts/android-sdk-manager.py

## Purpose
This Python script is a pinned, mirror-aware replacement for Android's `sdkmanager` in Rust CI Docker images. It resolves Android SDK packages from Google's repository metadata, writes lockfiles, uploads mirrored archives to S3, and installs locked packages into an SDK directory.

## Important APIs/Data Structures
The central `Package` class stores `path`, archive `url`, expected `sha1`, and dependency paths. `Lockfile` maps package paths to `Package` objects and recursively adds dependencies. CLI subcommands are `add-to-lockfile`, `update-mirror`, and `install`.

## Control Flow
Repository XML is fetched from `REPOSITORIES`, parsed with `xml.etree.ElementTree`, filtered for `HOST_OS`, and converted into packages. Installation downloads each archive from the Rust mirror, verifies SHA-1, unzips it, and moves the single extracted directory into the SDK path derived from semicolon-delimited Android package names.

## Dependencies
It depends on Python stdlib modules, `curl`, `unzip`, and optionally `aws s3 mv`. Network inputs are Google Android repository XML and the Rust CI mirror bucket.

## Integration Points
`android-sdk.sh` calls `install` with `/android/sdk/android-sdk.lock`. Lockfiles are the contract between package selection, mirroring, and Docker image installation.

## Risks
Risks include repository schema changes, SHA-1 or URL drift, mirror upload mistakes, and assumptions that each zip contains exactly one top-level directory.

## Test/Build Signals
Strong signals are successful lockfile generation, S3 mirror synchronization, hash-verified downloads, and an Android SDK tree usable by `avdmanager`.
