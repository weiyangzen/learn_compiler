# Research: sources/yasm/modules/objfmts/bin/tests/multisect/follows-notfound-err.asm

## Purpose
Negative fixture for missing target validation in the `follows=` section attribute.

## Important APIs/Data Structures
Uses `section foo follows=bar`, where `bar` is never declared.

## Control Flow
Parsing succeeds, but section dependency resolution should fail when resolving the named predecessor.

## Dependencies
Depends on the bin object format maintaining a section-name table and emitting a stable diagnostic for unresolved follow targets.

## Integration Points
Included in the multisect harness as an expected-error test.

## Risks
If missing targets are silently ignored, section ordering could change without an obvious assembly error.

## Test/Build Signals
Passing requires nonzero exit status and exact warning/error output matching the fixture's `.errwarn`.
