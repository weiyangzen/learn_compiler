# Research: sources/rust/compiler/rustc_codegen_gcc/tests/failing-ui-tests-without-128bit-integers.txt

## Purpose

`failing-ui-tests-without-128bit-integers.txt` is a curated allowlist of Rust tests in the UI tests on targets without 128-bit integer support bucket that are known not to pass under rustc_codegen_gcc at the recorded state.

## Important APIs/Data Structures

The file's primary data structure is the newline-separated list of upstream test paths. Blank lines or comments, if present, are operational metadata for humans and scripts rather than executable Rust code.

## Control Flow

The test infrastructure reads the list to skip, classify, or report known failures. Control flow is external: entries are matched against test names during suite selection or failure triage.

## Dependencies

Dependencies are the surrounding GCC backend test runner and the upstream Rust test tree paths named by each line. The file has no code-level imports.

## Integration Points

The file integrates with backend triage by separating expected failures from new regressions. It is also a coordination point for removing entries when GCC backend support improves.

## Risks

The main risk is drift: an entry may be fixed but remain listed, or an upstream test may move or change semantics. Overbroad failure lists can hide real regressions.

## Test/Build Signals

Signals are changes in the upstream test suite and local test runs that either still reproduce the failure class or demonstrate that an entry can be removed.
