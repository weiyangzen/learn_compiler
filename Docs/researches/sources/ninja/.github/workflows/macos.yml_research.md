# Research: sources/ninja/.github/workflows/macos.yml

## Purpose

`macos.yml` defines Ninja's macOS CI and release binary workflow. It builds a Release Ninja binary with CMake/Xcode for both arm64 and x86_64 and packages it as a zip artifact.

## Important APIs and Data Structures

- Triggers are pull requests, branch pushes, and published releases.
- The `build` job runs on `macos-14`.
- `MACOSX_DEPLOYMENT_TARGET=10.15` controls compatibility.
- CMake is invoked with Xcode and `CMAKE_OSX_ARCHITECTURES=arm64;x86_64`.
- Release upload uses `ncipollo/release-action`.

## Control Flow

The workflow checks out the repository, installs `re2c` with Homebrew, configures a universal Release build, builds it, runs `ninja_test`, archives `build/Release/ninja`, uploads the artifact, and uploads it to the release when the trigger is a published release.

## Dependencies

It depends on GitHub macOS runners, Xcode, Homebrew, re2c, CMake, 7z availability, checkout, upload-artifact, and release-action.

## Integration Points

This workflow covers the macOS distribution artifact and validates Ninja's CMake build on Apple's toolchain and universal binary configuration.

## Risks

Homebrew package or macOS runner image changes can affect reproducibility. Only Release tests are run. The artifact name is generic (`ninja-binary-archives`), so consumers rely on workflow context and zip filename for platform identity.

## Test and Build Signals

Signals include successful universal CMake/Xcode Release build, passing `build/Release/ninja_test`, zip creation, artifact upload, and release asset upload for published releases.
