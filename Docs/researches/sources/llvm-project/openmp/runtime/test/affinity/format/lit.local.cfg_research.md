# Research: sources/llvm-project/openmp/runtime/test/affinity/format/lit.local.cfg

## Purpose
This file is an empty local lit configuration placeholder for the affinity format test directory.

## Important APIs/data structures
There are no Python statements, lit directives, substitutions, or data structures in the file.

## Control flow
No control flow is defined. Lit will load the file as a directory-local config and receive no local changes.

## Dependencies
The file has no direct dependencies. The surrounding directory depends on parent lit configuration and the `check.py` helper used by individual tests.

## Integration points
Its presence provides a place for future directory-scoped lit configuration without changing current behavior.

## Risks
Because it is empty, it cannot accidentally alter test behavior. The only risk is assuming it enforces local features or excludes when it does not.

## Test/build signals
There is no direct runtime signal. Lit should continue using inherited configuration for all tests in this directory.
