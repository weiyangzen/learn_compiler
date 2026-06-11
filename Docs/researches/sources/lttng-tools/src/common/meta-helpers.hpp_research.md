# Research: sources/lttng-tools/src/common/meta-helpers.hpp

Source group: `group-007334-de36b144bfc1`
Grouped report: `Docs/researches/groups/group-007334-de36b144bfc1_research.md`

## `sources/lttng-tools/src/common/meta-helpers.hpp`
- Purpose: defines a metaprogramming helper that manufactures a `std::unique_ptr` deleter type from a plain C-style destroy function.
- Important symbols: `lttng::memory::create_deleter_class<WrappedType, DeleterFunction>` with nested `deleter` and call operator returning `std::unique_ptr<WrappedType, deleter>`.
- Dependencies/integration: supporting utility for `make-unique-wrapper.hpp`; decouples deleter type construction from repeated handwritten lambdas or structs.
- Risks/study notes: simple and compile-time only; correctness depends entirely on the deleter function signature matching `WrappedType *`.
