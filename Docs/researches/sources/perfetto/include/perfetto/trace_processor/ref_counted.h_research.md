# Research: sources/perfetto/include/perfetto/trace_processor/ref_counted.h

Source group: `group-007465-f0e78582ac54`
Grouped report: `Docs/researches/groups/group-007465-f0e78582ac54_research.md`

## `sources/perfetto/include/perfetto/trace_processor/ref_counted.h`
Implements a simple non-thread-safe intrusive refcount base (`RefCounted`) and smart pointer (`RefPtr`). Important behavior includes explicit `AddRef`/`Release`, copy/move semantics, `ReleaseUnsafe`/`FromReleasedUnsafe`, and compile-time enforcement that `T` derives from `RefCounted`. It depends only on standard memory utilities and `perfetto/base/logging.h`; integration role is ownership infrastructure for `TraceBlob`/`TraceBlobView` and similar lightweight shared objects. Risk is clear: this is intentionally non-thread-safe and unsafe-release APIs can leak or double-manage if misused.
