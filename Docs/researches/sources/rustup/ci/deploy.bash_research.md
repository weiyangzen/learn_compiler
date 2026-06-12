# Research: sources/rustup/ci/deploy.bash

## Purpose

This Bash script orchestrates rustup release deployment between dev and prod environments by invoking `sync-dist.py` with live-run mode.

## Important APIs and Data Structures

Important items are strict shell settings, `CI_DIR`, `LOCAL_RUSTUP_DIR`, `usage()`, `run()`, mode/version argument parsing, and `dev`/`prod` case branches.

## Control Flow

For `dev`, the script optionally removes `local-rustup`, syncs dev dist to local, archives local dist to dev, and updates the dev release version. For `prod`, it archives local dist to prod, syncs local dist to prod, and updates the prod release version.

## Dependencies

It depends on Bash, Python 3, `sync-dist.py`, AWS credentials configured for S3/CloudFront, and a valid release version argument.

## Integration Points

The script integrates with manual rustup release operations and the local staging directory used by `sync-dist.py`.

## Risks

Risks include destructive removal of `local-rustup` after confirmation, deploying the wrong version string, relying on local staged artifacts for prod, and live AWS mutations with limited preflight checks.

## Test and Build Signals

Signals are successful `./deploy.bash dev VERSION` and `./deploy.bash prod VERSION` runs, plus follow-up self-update testing against the dev update root.
