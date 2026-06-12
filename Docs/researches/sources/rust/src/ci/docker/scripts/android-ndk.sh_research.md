# Research: sources/rust/src/ci/docker/scripts/android-ndk.sh

## Purpose

This shared Docker helper downloads and installs the Android NDK used by Rust Android CI images.

## Important APIs and Data Structures

The important function is `download_ndk`, and the output is an unpacked Android NDK at the path expected by later Docker layers and bootstrap commands.

## Control Flow

The script runs with shell tracing, downloads the configured NDK archive, extracts it, and arranges the directory layout/environment so Android target builds can find compilers, linkers, and sysroots.

## Dependencies

It depends on shell utilities, network access to the NDK archive location, unzip/tar support as appropriate, and Android SDK/NDK version conventions.

## Integration Points

Android Docker images use this after base package setup. Rust target configuration and linker wrappers rely on the installed NDK paths.

## Risks

NDK URL/version changes can break downloads or alter directory names. Wrong NDK versions can cause target link/test failures that appear later in bootstrap rather than during installation.

## Test and Build Signals

Signals are successful Docker build, expected NDK directory present, and Android target builds linking through NDK compilers.
