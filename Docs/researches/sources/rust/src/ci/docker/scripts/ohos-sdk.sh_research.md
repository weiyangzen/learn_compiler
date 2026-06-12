# Research: sources/rust/src/ci/docker/scripts/ohos-sdk.sh

## Purpose
This script installs the OpenHarmony/OHOS native Linux SDK into `/opt/ohos-sdk`.

## Important APIs/Data Structures
The `URL` points at OpenHarmony 5.0.0 release SDK archive. The script extracts `linux/native-linux-x64-5.0.0.71-Release.zip` from the tarball and unzips it.

## Control Flow
It streams the tarball into `/tmp`, creates `/opt/ohos-sdk`, unzips the native SDK there, and removes the temporary zip.

## Dependencies
It depends on curl, tar, unzip, network access to Huawei Cloud, and `/opt` write permission.

## Integration Points
The OHOS Clang wrapper scripts under `scripts/ohos/` execute compilers from `/opt/ohos-sdk/native/llvm/bin` and use `/opt/ohos-sdk/native/sysroot`.

## Risks
No checksum verification is performed. The archive path is version-specific and will break if the SDK tarball layout changes.

## Test/Build Signals
Signals include a populated `/opt/ohos-sdk/native` tree and successful OHOS target builds through the wrapper scripts.
