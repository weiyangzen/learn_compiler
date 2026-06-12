# Research: sources/rust/src/ci/scripts/verify-stable-version-number.sh

## Purpose
This script prevents stable CI from building artifacts with a version number that has already been published.

## Important APIs/Data Structures
It reads `src/ci/channel` and `src/version`, then probes `https://static.rust-lang.org/dist/channel-rust-${version}.toml`.

## Control Flow
If the channel is not stable, it prints a skip message and exits successfully. On stable, it uses `curl --silent --fail` to check whether the version already exists and fails if so.

## Dependencies
It depends on curl, network access to static.rust-lang.org, and accurate channel/version files.

## Integration Points
Stable release branch CI uses this to catch forgotten version bumps before release artifacts are produced.

## Risks
Network failures are treated like "not released" because curl failure takes the success path. That avoids blocking on transient fetch errors but can miss a duplicate under outage.

## Test/Build Signals
Signals are explicit messages stating whether the stable version matches an existing release.
