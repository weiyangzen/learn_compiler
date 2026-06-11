# Research: sources/perfetto/bazel/rules.bzl

Source group: `group-007457-defc3fc010d9`
Grouped report: `Docs/researches/groups/group-007457-defc3fc010d9_research.md`

## `sources/perfetto/bazel/rules.bzl`
- Purpose: central macro layer for Perfetto’s Bazel build. It wraps native rules, injects default C/C++ flags, exposes Android/proto/codegen helpers, and provides override hooks for embedders.
- Important symbols/configuration: `default_cc_args()`, `_rule_override()`, `_merge_dicts()`, specialized macros like `perfetto_cc_protozero_library`, `perfetto_cc_ipc_library`, `perfetto_cc_protocpp_library`, `perfetto_android_jni_library`, `perfetto_cpp_blob_header`, `perfetto_cc_tp_tables`, plus noop AI skill macros.
- Dependencies: relies heavily on `PERFETTO_CONFIG` for root labels, dep targets, default copts/cxxopts, and override dispatch. Also loads `proto_gen`, `proto_descriptor_gen`, custom Android instrumentation rule, and `rules_android` Java/Android rules.
- Integration role: this is the Bazel compatibility surface. Perfetto BUILD files can call `perfetto_*` macros while embedded environments redirect behavior via `PERFETTO_CONFIG.rule_overrides`.
- Risks: several macros depend on naming conventions instead of providers, especially `_proto_deps = [d for d in deps if d.endswith("_protos")]`; misnamed targets will fail. `_merge_dicts` only supports string/bool/list/select types. `perfetto_android_jni_library` rewrites target names and restricts compatibility to Android, which can surprise callers.
- Study notes: read this file together with `standalone/perfetto_cfg.bzl`; the config struct explains why these wrappers exist. The `perfetto_label()` helper is also key for standalone vs embedded label resolution.
