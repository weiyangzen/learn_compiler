# Research: sources/perfetto/gn/perfetto_android_sdk.gni

Source group: `group-007460-516e89ee64dd`
Grouped report: `Docs/researches/groups/group-007460-516e89ee64dd_research.md`

## `sources/perfetto/gn/perfetto_android_sdk.gni`
Defines metadata-only templates for GN-to-Android/Bazel generation: `perfetto_android_jni_library`, `perfetto_android_library`, `perfetto_android_app`, and `perfetto_android_instrumentation_test`. These actions mostly emit stub files via `touch_file.py` while storing manifests, resource globs, suffixes, and dependency labels in GN metadata for external generators to consume. Integration role is translation scaffolding rather than native build output; risk is that correctness depends on downstream metadata consumers, not on GN itself.
