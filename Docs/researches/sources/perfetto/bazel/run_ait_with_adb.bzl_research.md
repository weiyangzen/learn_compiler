# Research: sources/perfetto/bazel/run_ait_with_adb.bzl

Source group: `group-007457-defc3fc010d9`
Grouped report: `Docs/researches/groups/group-007457-defc3fc010d9_research.md`

## `sources/perfetto/bazel/run_ait_with_adb.bzl`
- Purpose: custom Bazel `test` rule that turns an app APK plus test APK into an executable shell test driver using `adb`.
- Important symbols/configuration: `_get_apk_info()` abstracts over `ApkInfo` vs `StarlarkApkInfo`; `_android_instrumentation_test_impl()` expands a shell template and assembles runfiles; hidden attrs bind `adb`, `aapt2`, and the shell template.
- Dependencies: requires Android build providers from `rules_android`, uses `@androidsdk` tool labels, and depends on `run_ait_with_adb.sh` as the template payload.
- Integration role: lets Bazel run Android instrumentation tests outside Tradefed by materializing a runnable host-side script.
- Risks: template substitution key `%%appt2_tool_path%%` preserves a spelling inconsistency with `aapt2`; safe only if template matches exactly. The rule assumes signed APKs are present on the providers and that the exec environment can talk to a connected device.
- Study notes: the custom rule is thin; most runtime behavior lives in the shell template.
