# Research: sources/rustup/ci/cloudfront-invalidation.txt

## Purpose

This text file lists rustup distribution paths that should be invalidated or refreshed in CloudFront after release deployment.

## Important APIs and Data Structures

Important data is a newline-delimited path list covering `rustup/*`, website files, release metadata, and per-target `rustup-init` binaries plus `.sha256` files for many supported triples.

## Control Flow

There is no executable control flow. Release tooling or maintainers consume the list as invalidation input after syncing artifacts.

## Dependencies

It depends on CloudFront path semantics and the rustup dist tree layout under `rustup/`.

## Integration Points

The file integrates with the release process documented in `sync-dist.py` and `deploy.bash`, where CloudFront invalidation is the final cache-refresh step.

## Risks

Risks include missing new target triples, retaining obsolete target paths, invalidating too broad or too narrow a path set, and mismatch between `deploy/` output and this list.

## Test and Build Signals

Signals are successful CloudFront invalidation requests and users receiving updated installer binaries and checksums after release.
