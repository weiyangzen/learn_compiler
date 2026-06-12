# Research: sources/rust/src/ci/citool/src/analysis.rs

## Purpose

This module renders metrics analysis for bootstrap runs, including step duration tables, parent/current step diffs, test result summaries, debuginfo statistics, aggregate test outcome differences, and largest job duration changes.

## Important APIs and Data Structures

Public APIs are `output_bootstrap_stats`, `output_test_diffs`, and `output_largest_job_duration_changes`. Internal structures include `TestSuiteRecord`, `AggregatedTestDiffs`, `TestOutcomeDiff`, `TestDiff`, `TestSuiteData`, and `Test`. Helpers aggregate suites/tests, format durations, compute diffs, render Markdown tables/details blocks, and format GitHub job links.

## Control Flow

Bootstrap stats convert each invocation into a `BuildStep` tree, print full timing tables, and optionally diff against matching parent invocations. Test summaries aggregate pass/ignore/fail counts by suite and debugger kind. Test diffs compare parent/current metrics per job, remove noisy doctests, group by shared job sets and stage, cap displayed diffs, and print a job-group index. Duration changes sum invocation durations per job and rank absolute percentage deltas.

## Dependencies

It depends on `build_helper::metrics`, `diff`, `HashMap`/`BTreeMap`/`HashSet`, citool `metrics::get_test_suites`, `JobMetrics`, `JobInfoResolver`, and utility output helpers.

## Integration Points

Postprocess and post-merge citool commands call this module to produce human-readable CI summaries, PR comparison details, and links back to GitHub Actions job summaries.

## Risks

Metrics schemas and test names are normalized by convention; doctest detection is heuristic. Duration percentage math can be noisy or divide poorly on very small durations. Limiting diffs to 100 avoids huge reports but can hide some changes. Link resolution depends on CI metadata and GitHub API availability.

## Test and Build Signals

Signals are useful Markdown output from real parent/current metrics, stable suite aggregation counts, correct stage grouping, no panics on missing parent metrics, and meaningful duration-change reports for t-infra review.
