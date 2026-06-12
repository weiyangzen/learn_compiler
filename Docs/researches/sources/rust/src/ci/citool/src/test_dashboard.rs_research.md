# Research: sources/rust/src/ci/citool/src/test_dashboard.rs

## Purpose

This module generates an HTML dashboard of compiletest results from CI metrics, grouped by suite, filesystem directory, revision, job, stage, and target.

## Important APIs and Data Structures

The public API is `generate_test_dashboard`. Internal helpers include `write_page`, `gather_test_suites`, `build_test_group`, and `normalize_test_name`. Data structures include `TestSuites`, `TestSuite`, `TestResults`, `Test`, `TestMetadata`, `TestGroup`, and `TestSuitesPage`, with Askama templates `test_group.askama` and `test_suites.askama`.

## Control Flow

Generation downloads current auto job metrics, gathers compiletest suites only, normalizes test names by removing suite prefixes and path delimiter differences, splits revision suffixes at `#`, records passed/ignored metadata, warns about failures, recursively groups tests by path components, creates the output directory, and writes `index.html` through Askama.

## Dependencies

It depends on citool metrics downloads, `build_helper::metrics` test outcome metadata, Askama templates, filesystem output, path normalization utilities, and the job database.

## Integration Points

The `test-dashboard` CLI subcommand calls this module. The generated dashboard gives developers a browsable view of executed tests across the auto CI matrix.

## Risks

Only compiletest suites are included; cargo package tests are skipped. Failed tests are warned but not represented like pass/ignore entries. Name normalization assumes compiletest naming conventions, and recursive grouping assumes slash-delimited paths after normalization.

## Test and Build Signals

Signals are successful dashboard generation for a real commit SHA, an `index.html` file in the output directory, nonzero test counts, meaningful grouping by suite/directory, and no Askama render errors.
