# Research: sources/rust/src/ci/docker/scripts/android-start-emulator.sh

## Purpose
This wrapper starts the Android emulator in the background for CI and then delegates to the command passed as arguments.

## Important APIs/Data Structures
It sets `SHELL=/bin/bash` because the emulator checks the shell path. The emulator target is hard-coded as `@armeabi-v7a-21`.

## Control Flow
The script enables tracing, exports `SHELL`, launches `emulator` with nested `nohup`, classic engine, no window, and a larger partition, then `exec`s the original command.

## Dependencies
It depends on Android emulator binaries and on an AVD named `armeabi-v7a-21`, normally created during Android SDK image setup.

## Integration Points
It is used as a CI command wrapper for Android jobs, keeping the emulator alive while the Rust build or test command executes.

## Risks
The AVD name is fixed and may diverge from `android-sdk.sh` if the locked system image changes. The classic engine choice is tied to a historical time-test issue and may become incompatible with newer images.

## Test/Build Signals
Signals are emulator startup logs outside stdout and successful execution of the delegated command. Failures typically appear as device-not-found or test timeout errors later in the job.
