# Research: sources/rust/src/tools/rustfmt/.github/workflows/upload-assets.yml

## Purpose

Defines rustfmt release-asset builds and optional upload on GitHub release creation.

## Important APIs and Data Structures

The workflow triggers on push, release creation, and manual dispatch. The `build-release` job matrix covers Linux, macOS, Windows GNU, and Windows MSVC x86_64 builds with per-entry OS, rust toolchain label, and target.

## Control Flow

Each job checks out sources, installs rustup and the target, adds MinGW path for GNU Windows, builds release binaries, stages docs/licenses and executables, creates `.tar.gz` or `.zip` archives by platform, stores `ASSET`, and uploads it when the event is a release.

## Dependencies

Depends on GitHub Actions runners, rustup, Cargo release builds, shell/PowerShell availability, `7z` on Windows, tar on Unix, and `actions/upload-release-asset@v1` with `GITHUB_TOKEN`.

## Integration Points

Integrated with rustfmt distribution by producing downloadable artifacts for release tags.

## Risks

Risks include asset names depending on `github.event.release.tag_name` even for non-release events, platform-specific archive command failures, stale binary lists, and the older upload-release-asset action.

## Test and Build Signals

Signals are successful archive creation in every matrix job and upload success on release events.
