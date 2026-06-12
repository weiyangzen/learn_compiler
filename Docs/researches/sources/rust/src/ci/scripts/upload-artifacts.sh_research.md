# Research: sources/rust/src/ci/scripts/upload-artifacts.sh

## Purpose
This script gathers Rust CI artifacts and uploads them to S3 for later promotion, inspection, or release processing.

## Important APIs/Data Structures
It uses `upload_dir`, platform-dependent `build_dir`, deployment variables `DEPLOY`, `DEPLOY_ALT`, `DEPLOY_BUCKET`, optional `DEPLOY_TOOLSTATES_JSON`, and `ciCommit`. It writes `package-version`, CPU stats, metrics, and optional toolstate JSON.

## Control Flow
It creates a temp upload directory, moves dist artifacts for deploy builders, writes channel or stable version metadata, copies CPU and metrics JSON, includes toolstate data if present, lists files, chooses `rustc-builds` or `rustc-builds-alt`, uploads recursively to S3, and writes artifact links to the GitHub summary for `.xz` files.

## Dependencies
It depends on `shared.sh`, AWS CLI, GitHub Actions environment variables, built `dist` and metrics outputs, and S3 credentials.

## Integration Points
Production jobs from `jobs.yml` set deployment bucket and AWS access IDs. Release tooling consumes uploaded artifacts and `package-version`.

## Risks
Missing metrics or CPU CSV files will fail due to strict shell mode. Moving all dist files removes them from the build tree.

## Test/Build Signals
Signals are listed upload files, successful `aws s3 cp`, and GitHub summary links for archive artifacts.
