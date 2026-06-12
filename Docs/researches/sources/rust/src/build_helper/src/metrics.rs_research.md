# Research: sources/rust/src/build_helper/src/metrics.rs

## Purpose

This module defines the JSON schema and formatting helpers for bootstrap metrics, including invocations, nested rustbuild steps, test suites, outcomes, system stats, and derived build-step timing trees.

## Important APIs and Data Structures

Important data structures are `JsonRoot`, `CiMetadata`, `JsonInvocation`, `JsonNode`, `TestSuite`, `TestSuiteMetadata`, `Test`, `TestOutcome`, `JsonInvocationSystemStats`, `JsonStepSystemStats`, `DebuggerKind`, and `BuildStep`. Public helpers include `BuildStep::from_invocation`, `find_all_by_type`, `linearize_steps`, `format_build_steps`, and `escape_step_name`.

## Control Flow

Serde deserializes metrics JSON, using `null_as_f64_nan` for nullable durations/stats. `BuildStep::from_invocation` recursively converts `JsonNode::RustbuildStep` nodes into an accumulated duration tree while dropping `TestSuite` nodes from timing output. Formatting walks the tree in hierarchical order and emits a fixed-width duration table.

## Dependencies

It depends on `serde_derive`, `serde`, `std::time::Duration`, and the metrics JSON emitted by bootstrap. Citool imports these types for postprocessing, dashboards, and comparisons.

## Integration Points

This is the contract between bootstrap metrics producers and CI analysis consumers. Citool loads `JsonRoot`, extracts test suites, compares durations, links CI metadata to GitHub jobs, and renders reports from these structures.

## Risks

Schema changes are high risk because old metrics may still be downloaded from CI artifacts. Duration math must tolerate NaN values. Markdown escaping is necessary for generic step names. Misclassifying test suites or debugger tests can skew reports.

## Test and Build Signals

Signals are successful serde round-trips on real `metrics.json`, citool postprocess output, stable formatted timing trees, correct test suite extraction, and compatibility with older format versions where `format_version` is absent.
