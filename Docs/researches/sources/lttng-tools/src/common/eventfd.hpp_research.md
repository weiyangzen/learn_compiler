# Research: sources/lttng-tools/src/common/eventfd.hpp

Source group: `group-007332-8a0c503d1731`
Grouped report: `Docs/researches/groups/group-007332-8a0c503d1731_research.md`

## `sources/lttng-tools/src/common/eventfd.hpp`
Declares the `lttng::eventfd` class as a non-copyable, non-movable subclass of `stream_descriptor`. The public API is intentionally small: constructor, inherited `fd()`, `increment()`, and `decrement()`. Dependencies are just `common/stream-descriptor.hpp` and `<cstdint>`. Integration role: this header exposes a safer synchronization/file-descriptor abstraction to the rest of the C++ codebase. Study note: the comment says `decrement()` returns the “new value” of the counter, but Linux `eventfd` read semantics actually return the value read from the counter; consumers should verify intended wording against the base read behavior.
