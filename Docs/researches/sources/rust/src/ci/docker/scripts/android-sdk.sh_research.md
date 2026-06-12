# Research: sources/rust/src/ci/docker/scripts/android-sdk.sh

## Purpose
This shell script installs a pinned Android SDK into CI and creates an Android Virtual Device matching the locked system image.

## Important APIs/Data Structures
The key environment value is `ANDROID_HOME=/android/sdk`. `LOCKFILE` points at `${ANDROID_HOME}/android-sdk.lock`. The script extracts API level and ABI by grepping the lockfile for `system-images` entries.

## Control Flow
The script extends `PATH` for Android SDK tools, invokes `/scripts/android-sdk-manager.py install`, parses the lockfile into `api` and `abi`, then pipes `no` into `avdmanager create avd` to create an emulator profile named `$abi-$api`.

## Dependencies
It depends on the custom Android SDK manager, a preexisting lockfile, Android command-line tools including `avdmanager`, and shell utilities `cat`, `grep`, `sed`, and `awk`.

## Integration Points
This is the Docker-image setup layer used before Android CI tests. It integrates with `android-start-emulator.sh`, which expects an AVD name from the installed SDK image.

## Risks
The parsing assumes one relevant `system-images` lockfile line and a fixed Android package path format. Multiple or missing system images can produce wrong `api` or `abi` values.

## Test/Build Signals
Build success is visible when SDK package extraction completes and `avdmanager create avd` exits successfully.
