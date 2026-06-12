# Research: sources/rust/src/ci/docker/host-x86_64/dist-various-1/install-emscripten.sh

## Purpose

This Docker helper installs Emscripten SDK support into the `dist-various-1` CI image.

## Important APIs and Data Structures

The script interface is the installed `emsdk`/Emscripten toolchain. It installs prerequisite packages, clones `emscripten-core/emsdk`, and runs the SDK install/activate steps needed for wasm/emscripten Rust targets.

## Control Flow

It updates apt metadata, installs required host packages, clones the emsdk repository, enters it, installs the selected SDK version, activates it, and leaves environment/toolchain files for subsequent Docker layers or CI commands.

## Dependencies

It depends on apt, git, network access to GitHub, the selected emsdk version, Python/node dependencies pulled by emsdk, and Docker layer filesystem paths.

## Integration Points

The dist-various CI image uses this to build or test Emscripten-related Rust targets. Later bootstrap invocations rely on the activated SDK being available.

## Risks

Unpinned or moving emsdk behavior can change installed tools. GitHub/network failures break image builds. Activation environment must be reflected in later shells or Dockerfile ENV settings.

## Test and Build Signals

Signals are successful Docker build, `emcc`/emsdk availability, and downstream Rust Emscripten target tests/builds passing.
