# Research: sources/perfetto/src/android_sdk/perfetto_sdk_for_jni/BUILD.gn

Source group: `group-007483-c78133e71a74`
Grouped report: `Docs/researches/groups/group-007483-c78133e71a74_research.md`

## `sources/perfetto/src/android_sdk/perfetto_sdk_for_jni/BUILD.gn`
- Purpose: defines the JNI-facing Perfetto tracing wrapper as two `source_set`s: public headers in `perfetto_sdk_for_jni_public`, implementation in `perfetto_sdk_for_jni`, plus a dedicated unittest target.
- Important config: hard-gated by `assert(enable_perfetto_android_java_sdk)`; implementation links `default_deps` plus Perfetto public C/ABI headers, with a comment explaining split static vs dynamic linkage needs between tests and JNI consumers.
- Integration/risks/study notes: tests depend on trace protos, `src/base`, and `src/android_sdk/shared_lib`; the public-header-only dep is deliberate build glue, so this file matters for ABI packaging and link-mode correctness more than feature logic.
