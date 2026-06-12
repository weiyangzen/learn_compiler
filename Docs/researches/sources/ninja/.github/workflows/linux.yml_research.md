# Research: sources/ninja/.github/workflows/linux.yml

## Purpose

`linux.yml` defines Ninja's main Linux CI workflow. It builds, tests, lints, packages, and release-uploads Linux binaries across Fedora, Rocky Linux, Ubuntu containers, x86_64, and ARM runners.

## Important APIs and Data Structures

- Triggers are pull requests, branch pushes, and published releases.
- Jobs include `fedora`, `build`, `test`, and `build-with-python`.
- Matrices cover host OS/architecture and Ubuntu container versions.
- Tooling includes CMake, Ninja, GTest, re2c, clang-tidy, scan-build, ASAN, pytest, codespell, and 7z.
- Release uploads use `ncipollo/release-action`.

## Control Flow

`fedora` performs linting, CMake multi-config builds, clang-tidy, and debug/release test runs including Python output and jobserver tests. `build` performs ASAN/debug and release builds in Rocky Linux, creates zipped release artifacts, and uploads them. `test` builds and tests GCC and Clang debug/release configurations across Ubuntu images. `build-with-python` exercises `configure.py --bootstrap`, `./ninja all`, syntax tests, and output tests.

## Dependencies

The workflow depends on GitHub Actions runners, Linux container registries, distro package repositories, action versions, and compiler/test tools installed at runtime.

## Integration Points

It is the central CI integration for Ninja's CMake and Python build systems, unit tests, Python tests, static analysis, packaging, and release artifact generation.

## Risks

Container package drift can break builds. The `codespell` action follows `master`, which may change unexpectedly. Release upload paths are gated only on `github.event.action == 'published'`, so release-specific behavior depends on event shape. Some jobs use broad matrices, increasing maintenance cost.

## Test and Build Signals

Signals include clean `misc/ci.py`, clang-tidy builds, ASAN debug tests, release tests, pytest coverage from build directories, jobserver tests, zipped artifacts, and release upload success on published release events.
