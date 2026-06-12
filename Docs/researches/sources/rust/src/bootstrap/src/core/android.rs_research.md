# Research: sources/rust/src/bootstrap/src/core/android.rs

## Purpose
This file detects Android targets for bootstrap and derives basic Android test/deployment settings.

## Important APIs/Data Structures
The `Android` struct contains `adb_path`, `adb_test_dir`, and `android_cross_path`. The function `discover_android(builder, target)` returns `Option<Android>`.

## Control Flow
`discover_android` returns `None` unless the target triple contains `android`. For Android targets it sets `adb_path` to `adb`, uses `/data/local/tmp/work` as the test directory, and, outside dry-run mode, derives the Android cross path by walking two parents up from the target C compiler path.

## Dependencies
It depends on `Builder`, `TargetSelection`, and the configured C compiler path returned by `builder.cc(target)`. It uses `std::path::PathBuf`.

## Integration Points
The returned `Android` data is used by bootstrap steps that need adb and cross-toolchain paths for Android testing or deployment.

## Risks
The target detection is substring-based. The `parent().unwrap().parent().unwrap()` path derivation assumes a specific Android toolchain layout and will panic if the configured compiler path is unusual. Dry-run mode avoids path discovery.

## Test/Build Signals
Signals include Android target bootstrap/test runs that find adb, use the expected remote test directory, and derive cross paths correctly. Dry-run commands should succeed without requiring a real compiler path.
