# Research: sources/meson/test cases/common/268 install functions and follow symlinks/test.json

## Purpose
This JSON file supplies test harness metadata for the `268 install functions and follow symlinks` Meson regression case for install functions and follow symlinks. It records expected setup/test/install behavior that is external to the Meson DSL source itself.

## Important APIs/Data Structures
Important data structures are a top-level `dict` with 1 entries/items and keys `installed`.

## Control Flow
The Meson test harness reads this metadata before or around configure/build/test execution, then applies requested command-line options, expected failures, installed-file checks, or backend-specific assertions.

## Dependencies
Dependencies are the Meson test harness JSON schema and files produced by the adjacent case. Neighbor files in scope include `meson.build`.

## Integration Points
The file integrates source fixtures with higher-level Meson test orchestration, especially for cases that need setup options, expected errors, install verification, or platform/backend conditions.

## Risks
Schema key changes, stale expected paths, or mismatched command-line options can make a correct Meson behavior look like a test failure. The JSON often encodes platform-sensitive assumptions.

## Test/Build Signals
Signals are successful JSON parsing by the harness and agreement between declared expectations and actual setup/build/test/install results.
