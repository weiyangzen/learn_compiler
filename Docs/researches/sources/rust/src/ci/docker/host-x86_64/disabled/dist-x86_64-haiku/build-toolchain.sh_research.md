# Research: sources/rust/src/ci/docker/host-x86_64/disabled/dist-x86_64-haiku/build-toolchain.sh

## Purpose

This disabled Docker helper builds a Haiku cross toolchain/sysroot for historical Rust dist images.

## Important APIs and Data Structures

Important variables point to Haiku/buildtools checkouts, output/sysroot/package roots, and helper `hide_output`. Outputs include Haiku headers/libs and compiler tools arranged for cross builds.

## Control Flow

It clones Haiku and buildtools repositories, builds Jam, configures/generated Haiku cross build outputs, populates sysroot directories, and adjusts library/package-root contents for later Rust linking.

## Dependencies

It depends on bash, git, Haiku repositories, buildtools/Jam, filesystem layout expectations, and base image build dependencies.

## Integration Points

The disabled Haiku dist image used this to prepare target support. It remains a reference for re-enabling or debugging Haiku target provisioning.

## Risks

Disabled status means likely bitrot in repository URLs, branch defaults, required packages, and build commands. Symlink/library layout changes can break Rust linking.

## Test and Build Signals

Signals would be successful toolchain build and a Rust Haiku target build using the generated sysroot.
