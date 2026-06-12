# Research: sources/rust/src/ci/docker/host-x86_64/dist-x86_64-linux/dist-alt.sh

## Purpose

This alternate Linux dist script runs a narrower `x.py dist` path for the `dist-x86_64-linux-alt` job.

## Important APIs and Data Structures

The important interface is its `python3 ../x.py dist ...` invocation and the alternate artifact set it produces.

## Control Flow

It runs with strict shell tracing and delegates nearly all work to bootstrap's dist command, using flags appropriate for the alt distribution job.

## Dependencies

It depends on Python 3, `x.py`, the Docker image environment, and CI env variables shared with other dist jobs.

## Integration Points

The alt job publishes artifacts to the alternate CI artifact location used by citool's metrics URL suffix handling for `-alt` jobs.

## Risks

Small flag changes can change artifact layout or metrics naming. It must remain consistent with job names ending in `-alt` and artifact upload conventions.

## Test and Build Signals

Signals are successful alt dist job completion, expected artifacts uploaded under the alt path, and citool finding `metrics-<job>.json` with the alt suffix rule.
