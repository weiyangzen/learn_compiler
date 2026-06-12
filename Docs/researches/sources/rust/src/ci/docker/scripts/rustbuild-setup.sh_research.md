# Research: sources/rust/src/ci/docker/scripts/rustbuild-setup.sh

## Purpose
This script creates the unprivileged `rustbuild` user and prepares `/x-tools` ownership for cross-toolchain builds.

## Important APIs/Data Structures
It creates a system group `rustbuild`, a system user `rustbuild`, and directory `/x-tools` owned by that user/group.

## Control Flow
With tracing enabled, it runs `groupadd`, `useradd`, creates `/x-tools`, and changes ownership.

## Dependencies
It depends on root privileges and standard Linux user-management tools.

## Integration Points
`crosstool-ng-build.sh` re-execs as `rustbuild` when invoked as root and commonly writes generated toolchains under `/x-tools`.

## Risks
The script assumes the user and group do not already exist. Re-running it in an existing image layer can fail.

## Test/Build Signals
Signals are a present `rustbuild` user and writable `/x-tools` for subsequent crosstool-NG builds.
