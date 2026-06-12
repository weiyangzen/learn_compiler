# Research: sources/rustup/ci/sync-dist.py

## Purpose

This Python release script syncs rustup distribution artifacts among dev S3, local staging, prod S3, archive directories, release metadata, website files, and CloudFront invalidations.

## Important APIs and Data Structures

Important data includes accepted commands (`dev-to-local`, `local-to-dev-archives`, `update-dev-release`, `local-to-prod-archives`, `local-to-prod`, `update-prod-release`), `live_run`, bucket names, generated `release-stable.toml`, and `run_s3cmd()`.

## Control Flow

The script parses the command and optional version, selects dev or prod bucket, constructs an AWS CLI command, writes release metadata for update commands, runs S3 copies with `--dryrun` unless `--live-run` is supplied, syncs installer script and website content for relevant commands, and issues CloudFront invalidations for live release updates.

## Dependencies

It depends on Python standard libraries, AWS CLI, S3 bucket layout, CloudFront distribution IDs, local `local-rustup` staging files, and release process discipline.

## Integration Points

The script integrates with `deploy.bash`, manual release steps, `cloudfront-invalidation.txt` guidance, dev/prod rustup update roots, and archive bucket layout.

## Risks

Risks include string-splitting AWS commands rather than shell quoting, accidental live runs, stale CloudFront IDs, broad exclusions for old installer names, local staging drift, and Python 2-era style hiding modernization issues.

## Test and Build Signals

Signals are printed S3 commands, dry-run output by default, successful AWS CLI exit codes, generated `release-stable.toml`, and visible update-root behavior after deployment.
