# Research: sources/rust/src/ci/docker/scripts/android-base-apt-get.sh

## Purpose

This shared Docker helper installs base Debian/Ubuntu packages needed by Android-target CI images.

## Important APIs and Data Structures

Its interface is an apt package installation list for Android builds, run under `set -ex`.

## Control Flow

The script updates apt metadata and installs packages with `--no-install-recommends`, leaving the image with the native tools required by later Android SDK/NDK setup scripts.

## Dependencies

It depends on apt, Debian/Ubuntu package names, network access to configured package mirrors, and root permissions during Docker build.

## Integration Points

Android Dockerfiles source or run this before installing SDK/NDK layers and building Rust Android targets.

## Risks

Package names can change between base images. Missing `--no-install-recommends` entries may omit implicit tools that later scripts assumed were present. Apt mirror failures break image builds.

## Test and Build Signals

Signals are successful Docker layer build and later Android setup scripts finding all native prerequisites.
