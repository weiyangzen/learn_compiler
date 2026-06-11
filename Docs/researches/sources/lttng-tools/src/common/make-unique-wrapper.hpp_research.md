# Research: sources/lttng-tools/src/common/make-unique-wrapper.hpp

Source group: `group-007334-de36b144bfc1`
Grouped report: `Docs/researches/groups/group-007334-de36b144bfc1_research.md`

## `sources/lttng-tools/src/common/make-unique-wrapper.hpp`
- Purpose: provides a helper to wrap C-API resources in `std::unique_ptr` with a compile-time deleter function.
- Important symbols: `lttng::memory::free(Type *ptr)` adapter and `lttng::make_unique_wrapper<WrappedType, DeleterFunc>(WrappedType *instance)`.
- Dependencies/integration: builds on `meta-helpers.hpp` deleter-class generation and is intended for local RAII adoption around existing `create/destroy` or `malloc/free` APIs.
- Risks/study notes: this is a convenience wrapper, not a domain wrapper; ownership semantics stay exactly as defined by the passed deleter, so mismatch between allocator and deleter is the main hazard.
