# Research: sources/rust/src/ci/scripts/create-doc-artifacts.sh

## Purpose
This script compresses generated Rust documentation artifacts and names them using PR number, branch, commit, or timestamp.

## Important APIs/Data Structures
Inputs include `HEAD_SHA`, `GITHUB_EVENT_NAME`, `GITHUB_REF_NAME`, and `GITHUB_ENV`. It writes tarballs under `obj/artifacts/doc` and may set `DOC_ARTIFACT_NAME`.

## Control Flow
It derives a short revision, branch prefix, and artifact name. If `obj/staging/doc` exists, it creates `obj/artifacts/doc/${name}.tar.zst` using zstd tar compression and lists the output. If running in CI with `$GITHUB_ENV`, it exports the artifact name.

## Dependencies
It depends on Git, tar with zstd support, shell utilities, and the documentation staging directory.

## Integration Points
Documentation build jobs use this after docs are staged. Later artifact upload logic can refer to the generated name.

## Risks
If `HEAD_SHA` is unset under `set -u`, the test `[ -n "$HEAD_SHA" ]` assumes the variable exists. Missing `obj/staging/doc` silently produces no archive.

## Test/Build Signals
Signals are a `.tar.zst` under `obj/artifacts/doc`, listed file size, and `DOC_ARTIFACT_NAME` in the GitHub environment.
