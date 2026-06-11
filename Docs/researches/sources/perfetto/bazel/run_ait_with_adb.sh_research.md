# Research: sources/perfetto/bazel/run_ait_with_adb.sh

Source group: `group-007457-defc3fc010d9`
Grouped report: `Docs/researches/groups/group-007457-defc3fc010d9_research.md`

## `sources/perfetto/bazel/run_ait_with_adb.sh`
- Purpose: host-side script template for installing an app and test APK on a device and invoking `am instrument`.
- Important behavior: accepts at most one Bazel `--test_arg`, `--adb_flags=...`; extracts package names with `aapt2 dump packagename`; uninstalls old packages, installs fresh APKs, runs `androidx.test.runner.AndroidJUnitRunner`, and fails on common failure strings.
- Dependencies: relies on substituted paths for `adb`, `aapt2`, APKs, plus a live connected Android device/emulator.
- Integration role: executable produced by `android_instrumentation_test` rule; effectively the runtime harness for Bazel Android instrumentation tests.
- Risks: output parsing is string-based and intentionally partial. `filter_adb_output()` only strips known daemon/version-noise lines. The TODO notes lack of structured `am instrument -r` parsing. Quoted/unquoted handling of `ADB_FLAGS` is deliberate but shell-fragile if unexpected quoting is passed through Bazel.
- Study notes: package uninstall tolerates `DELETE_FAILED_INTERNAL_ERROR` as “not installed”; that is a notable policy decision rather than generic adb behavior.
