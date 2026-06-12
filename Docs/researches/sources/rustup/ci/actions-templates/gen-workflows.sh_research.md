# Research: sources/rustup/ci/actions-templates/gen-workflows.sh

## Purpose

This shell script generates `.github/workflows/ci.yaml` from the CI action templates by filtering `skip-*` marker lines and appending a computed conclusion `needs` list.

## Important APIs and Data Structures

Important functions and variables are `INPATH`, `OUTPATH`, `gen_job()`, `grep -v "skip-$2"`, a heredoc workflow header, ordered `gen_job` calls for platform/branch variants, and a Perl regex that extracts lines marked `# job-name`.

## Control Flow

The script overwrites `ci.yaml`, writes the common workflow header/triggers, expands each template with the appropriate skip filter, then appends all discovered job names under the conclusion job's `needs` section.

## Dependencies

It depends on POSIX `sh`, `dirname`, `grep`, `cat`, `perl`, and the exact marker-comment convention used in the template YAML files.

## Integration Points

It integrates directly with CI's `check` job, which reruns the script and requires no diff, and with every generated Actions job.

## Risks

Risks include marker comments appearing in unintended places, duplicate YAML keys surviving generation, brittle regex extraction for job names, and manual edits to generated `ci.yaml` being overwritten.

## Test and Build Signals

Signals are `./ci/actions-templates/gen-workflows.sh` success and a clean `git diff --exit-code` afterwards.
