# Research: sources/perfetto/src/trace_processor/importers/ftrace/BUILD.gn

Source group: `group-007506-47b39bdd4529`
Grouped report: `Docs/researches/groups/group-007506-47b39bdd4529_research.md`

## `sources/perfetto/src/trace_processor/importers/ftrace/BUILD.gn`
- Purpose: GN build definition for the ftrace importer subset, split into minimal/full production targets plus unit tests.
- Important configuration:
  - `source_set("minimal")`: only `ftrace_module.cc/h`; depends on common parser types and proto importer module.
  - `source_set("full")`: pulls the full importer/tracker stack, including `binder_tracker.*`, `drm_tracker.*`, parser/tokenizer/scheduler/GPU/syscall/systrace support.
  - `source_set("ftrace_descriptors")`: isolated descriptor support in `ftrace_descriptors.cc/h`.
  - `perfetto_unittest_source_set("unittests")`: currently builds `binder_tracker_unittest.cc` and `ftrace_sched_event_tracker_unittest.cc`.
- Dependencies:
  - Heavy reuse of shared Perfetto infra: `default_deps`, `protozero`, storage/tables/types/sorter, multiple protobuf-zero targets, and neighboring importer modules.
- Integration role: defines how binder/DRM trackers enter the trace processor build; `binder_tracker` and `drm_tracker` are only in `:full`, not `:minimal`.
- Risks:
  - Minimal/full split means code added to the wrong target can silently break reduced builds.
  - Full target has many cross-importer deps; dependency creep or header leakage is easy here.
- Study notes:
  - Tests link against `../ftrace:full`, so binder unit coverage exercises the real integrated tracker dependencies.
  - `ftrace_descriptors` is factored out, likely to avoid dragging the entire parser stack into smaller targets.
