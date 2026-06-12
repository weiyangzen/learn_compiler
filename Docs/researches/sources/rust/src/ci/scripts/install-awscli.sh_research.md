# Research: sources/rust/src/ci/scripts/install-awscli.sh

## Purpose
This script installs AWS CLI v2 on macOS ARM CI runners when it is not preinstalled.

## Important APIs/Data Structures
`AWS_VERSION=2.13.25` pins the package. Platform detection uses `isMacOS` and `uname -m`.

## Control Flow
On macOS `arm64`, it downloads `AWSCLIV2-${AWS_VERSION}.pkg` with retry and installs it with `sudo installer`. On macOS `x86_64`, it does nothing. Other macOS architectures are rejected.

## Dependencies
It depends on `shared.sh`, curl, sudo installer, and AWS's package hosting.

## Integration Points
Artifact upload and mirror synchronization scripts use `aws` commands, so this prepares missing host tooling for relevant runners.

## Risks
Only macOS ARM is installed here; assumptions about preinstalled AWS CLI elsewhere can break if runner images change.

## Test/Build Signals
Signals are successful package installation and later `aws s3` commands succeeding.
