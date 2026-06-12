# Research: sources/rust/library/coretests/tests/str.rs

## Purpose
This file documents that core string tests are not located here.

## Important APIs/Data Structures
It contains only the comment: all `str` tests live in `library/alloctests/tests/str.rs`.

## Control Flow
There is no executable code or local test function.

## Dependencies
There are no direct code dependencies in this file.

## Integration Points
The file acts as a placeholder in the coretests tree and points maintainers toward the allocation-backed string tests.

## Risks
The risk is organizational: adding core string tests here could duplicate or split coverage unexpectedly unless coordinated with the alloctests location.

## Test/Build Signals
There are no direct runtime signals. Compilation simply accepts the comment-only file.
