# Research: sources/ninja/.github/workflows/linux-musl.yml

## Purpose

`linux-musl.yml` defines a GitHub Actions workflow that builds and tests Ninja on Alpine Linux, covering musl libc with both the Python bootstrap path and the CMake build path.

## Important APIs and Data Structures

- Workflow triggers include manual dispatch, pull requests, branch pushes, and published releases.
- `concurrency` cancels older runs for the same workflow/ref.
- The single `build` job runs on `ubuntu-24.04` inside `alpine:edge`.
- The matrix covers `build_method: ["python", "cmake"]`.
- Steps install `python3`, `build-base`, `cmake`, and `re2c`.

## Control Flow

The job checks out the repository, installs Alpine dependencies, then branches by matrix value. The CMake branch configures Release with warnings as errors, builds, tests `build/ninja_test`, and moves the binary to `./ninja`. The Python branch bootstraps with `configure.py`, builds `all`, and runs `ninja_syntax_test.py`. Both branches append version and file metadata to the step summary.

## Dependencies

It depends on GitHub-hosted Ubuntu runners, Alpine container images, apk repositories, CMake, Python, a C++ toolchain, re2c, checkout, and shell tooling.

## Integration Points

This workflow validates portability beyond glibc and exercises both supported build generators. It complements the broader Linux workflow by using musl and a minimal container environment.

## Risks

`alpine:edge` is rolling and may introduce unrelated breakage. Python path skips `output_test.py` because it is commented. Release upload is not performed here despite the release trigger.

## Test and Build Signals

Signals include successful CMake configuration/build/test, successful Python bootstrap and self-build, passing `misc/ninja_syntax_test.py`, a runnable `./ninja --version`, and expected musl binary identification from `file`.
