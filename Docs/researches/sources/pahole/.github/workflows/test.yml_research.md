# Research: sources/pahole/.github/workflows/test.yml

## Purpose
This GitHub Actions workflow runs pahole's vmtest-based CI on pull requests, pushes, and a daily schedule for x86_64 and aarch64 Linux configurations.

## Important APIs/data structures
The workflow name is `dwarves-ci`. It defines a matrix of two entries: `LATEST` kernel on `ubuntu-24.04` for `x86_64` and `LATEST` kernel on `ubuntu-24.04-arm` for `aarch64`, both with LLVM 18 and `pahole: none`. It uses concurrency group `ci-test-${{ github.head_ref }}`.

## Control flow
Each matrix entry invokes the reusable workflow `./.github/workflows/vmtest.yml`, passing runner, kernel, architecture, LLVM version, and pahole input values.

## Dependencies
It depends on GitHub Actions reusable workflows, availability of Ubuntu x86_64 and ARM runners, and all dependencies encoded in `vmtest.yml`.

## Integration points
This is the top-level automated test workflow for kernel build/selftest coverage. It delegates all implementation to the reusable vmtest workflow and scripts.

## Risks
As with `build.yml`, `github.head_ref` may be empty on push events, causing broad concurrency cancellation. Kernel builds on ARM runners can be costly or capacity-limited. Passing `pahole: none` depends on `libbpf/ci/setup-build-env` interpreting that value as intended.

## Test/build signals
A passing matrix indicates both x86_64 and aarch64 vmtests completed, covering build-pahole, kernel build, selftests, and function comparison.
