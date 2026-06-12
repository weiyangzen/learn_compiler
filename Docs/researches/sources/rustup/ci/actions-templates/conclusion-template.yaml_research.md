# Research: sources/rustup/ci/actions-templates/conclusion-template.yaml

## Purpose

This template defines a final CI aggregation job that fails if any required job failed rather than succeeded or was skipped.

## Important APIs and Data Structures

Important structures are the `conclusion` job, `if: always()`, injected `needs` list, `toJson(needs)`, and a `jq` expression checking that every result is either `success` or `skipped`.

## Control Flow

After generation, `gen-workflows.sh` appends all template job names to `needs`. At runtime the job prints the needs JSON and executes the jq-derived boolean command.

## Dependencies

It depends on GitHub Actions job dependencies and `jq` being available on `ubuntu-latest`.

## Integration Points

The template integrates with branch protection by providing one stable final status over the matrix of generated jobs.

## Risks

Risks include a missing job in the generated `needs` list, jq expression drift, or treating intentionally cancelled jobs as failures.

## Test and Build Signals

Signals are the final `conclusion` job result and the generated needs list in `.github/workflows/ci.yaml`.
