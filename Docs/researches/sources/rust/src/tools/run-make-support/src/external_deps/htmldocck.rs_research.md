# Research: sources/rust/src/tools/run-make-support/src/external_deps/htmldocck.rs

## Purpose
This module creates commands for the `htmldocck` documentation checker used by rustdoc-related run-make tests.

## Important APIs/Data Structures
The public API is `htmldocck() -> Command`, which reads the checker path from the environment and returns the shared command wrapper.

## Control Flow
The function fetches the configured executable path and constructs a `Command` for caller-provided arguments and execution.

## Dependencies
It depends on `Command` and `env_var`.

## Integration Points
Rustdoc tests use this helper to validate generated HTML structure/content through the same command wrapper as other tools.

## Risks
Missing or misconfigured checker path panics. The module provides no typed flags, so callers must know htmldocck CLI syntax.

## Test/Build Signals
Successful htmldocck runs in rustdoc tests validate integration.
