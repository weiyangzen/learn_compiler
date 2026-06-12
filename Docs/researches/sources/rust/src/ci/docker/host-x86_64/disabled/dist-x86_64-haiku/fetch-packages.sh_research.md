# Research: sources/rust/src/ci/docker/host-x86_64/disabled/dist-x86_64-haiku/fetch-packages.sh

## Purpose

This disabled helper downloads Haiku package archives used by the historical Haiku Docker image.

## Important APIs and Data Structures

The script interface is a set of `.hpkg` files for LLVM and related libraries downloaded into the current directory.

## Control Flow

It invokes `wget` for fixed Haiku package URLs, relying on later image steps to unpack or consume those packages.

## Dependencies

It depends on `wget`, the Haiku package server, exact package names/versions, and network availability.

## Integration Points

It complements the disabled Haiku toolchain build script by fetching prebuilt packages needed in that image.

## Risks

Hard-coded package URLs are highly likely to expire or move. No checksums are visible in the script, so integrity depends on transport/server trust.

## Test and Build Signals

Signals would be all expected `.hpkg` files downloaded successfully and later Haiku image steps finding them.
