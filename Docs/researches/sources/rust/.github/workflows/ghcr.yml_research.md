# Research: sources/rust/.github/workflows/ghcr.yml

## Purpose
Mirrors DockerHub images used by Rust CI into GitHub Container Registry to avoid DockerHub rate limits.

## Important APIs/Data Structures
Uses scheduled/manual workflow, Docker login to `ghcr.io`, downloads `crane`, and copies a fixed list of images.

## Control Flow
On rust-lang/rust, the job checks out sources, authenticates to GHCR, downloads crane, iterates image names, normalizes destination names, and copies each DockerHub image to GHCR.

## Dependencies
Depends on GitHub package write permission, Docker, network access, crane release URL, and the image list matching CI needs.

## Integration Points
Feeds Rust CI infrastructure by ensuring required container images are available from GHCR.

## Risks
Crane version changes, image naming collisions, or missing package permissions can stop mirroring.

## Test/Build Signals
Workflow logs should show each image mirrored successfully to `ghcr.io/rust-lang/...`.
