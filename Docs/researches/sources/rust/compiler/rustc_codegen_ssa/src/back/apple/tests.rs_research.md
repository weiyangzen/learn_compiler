# Research: sources/rust/compiler/rustc_codegen_ssa/src/back/apple/tests.rs

## Purpose

`tests.rs` contains unit tests for the Apple backend helper functions in `apple.rs`, especially deployment-version triple rewriting and Xcode SDK lookup wrappers.

## Important APIs and Data Structures

- `test_add_version_to_llvm_target` checks `add_version_to_llvm_target` for macOS and iOS simulator triples.
- `lookup_developer_dir` exercises `xcode_select_developer_dir`.
- `lookup_sdk` exercises `xcrun_show_sdk_path` for `MacOSX` and validates `SDKSettings.plist`.
- `lookup_sdk_verbose` checks verbose `xcrun` stderr filtering/preservation.
- `try_lookup_invalid_sdk` validates diagnostic data for a missing SDK.

## Control Flow

The pure triple test always runs. The Xcode-dependent tests are marked ignored when the test host is not macOS. SDK tests call the private helpers through `use super::*`, inspect paths or stderr strings, and assert expected success or error variants.

## Dependencies

The tests depend on the sibling `apple.rs` module, `OSVersion`, the host operating system, installed Xcode or Command Line Tools, `xcrun`, `xcode-select`, and environment variables such as `SDKROOT`.

## Integration Points

These tests validate assumptions used by Apple target code during linking and target triple construction. They also lock in filtered stderr behavior used by SDK warnings.

## Risks

The tests that call Xcode tools are environment-sensitive and ignored off macOS. Verbose `xcrun` text can change across Xcode releases. The `lookup_sdk` SDK-root assertion involving `SDKROOT` appears sensitive to whether lookup was redirected by the environment, so host setup can affect the result.

## Test and Build Signals

Signals include passing `test_add_version_to_llvm_target` on all hosts, successful macOS runs of the ignored SDK tests when explicitly enabled, expected error variant shape for invalid SDKs, and stable stderr substrings across supported Xcode versions.
