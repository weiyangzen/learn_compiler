# Research: sources/rust/src/ci/docker/host-x86_64/disabled/dist-x86_64-dragonfly/build-toolchain.sh

## Purpose

This disabled Docker helper builds an x86_64 DragonFly BSD cross toolchain and sysroot for historical/disabled dist images.

## Important APIs and Data Structures

Important variables include binutils/GCC versions and helper `hide_output`; outputs include cross binutils, GCC, and DragonFly headers/libraries staged for Rust linking.

## Control Flow

The script downloads and builds binutils, downloads a DragonFly world archive for headers/libs, patches or arranges sysroot libraries, then downloads/configures/builds GCC for the DragonFly target.

## Dependencies

It depends on bash, curl, tar/bzip2/bsdtar, GNU build tools, DragonFly archive URLs, and GCC/binutils source archives.

## Integration Points

Although under `disabled`, it documents how the old DragonFly dist image provisioned target tooling and could be revived for future target maintenance.

## Risks

As a disabled script, bitrot risk is high: versions, URLs, patches, and base-image packages may no longer work. Hidden output can obscure the failing build phase.

## Test and Build Signals

Signals would be successful Docker image build if re-enabled, working DragonFly cross compiler, and Rust DragonFly target linking against the staged sysroot.
