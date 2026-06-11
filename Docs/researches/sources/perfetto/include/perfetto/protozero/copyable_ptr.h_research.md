# Research: sources/perfetto/include/perfetto/protozero/copyable_ptr.h

Source group: `group-007463-962594506198`
Grouped report: `Docs/researches/groups/group-007463-962594506198_research.md`

## `sources/perfetto/include/perfetto/protozero/copyable_ptr.h`
Deep-copying smart pointer wrapper used to keep generated protobuf headers hermetic while preserving copyability. It always owns a non-null `T`, implements deep copy/equality, and resets moved-from objects to a fresh default-constructed `T`. Risk is hidden heap indirection/cost in otherwise value-like generated objects.
