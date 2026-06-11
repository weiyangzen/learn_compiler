# Research: sources/systemtap/runtime/softfloat/softfloat_types.h

Source group: `group-007658-4766e00d9a56`
Grouped report: `Docs/researches/groups/group-007658-4766e00d9a56_research.md`

## `sources/systemtap/runtime/softfloat/softfloat_types.h`
Defines the raw storage types for 16/32/64/128-bit floats as integer-backed structs and the memory layout for 80-bit extended format. Integration role is ABI definition only: SoftFloat operates on these wrappers rather than native C `float`/`double`. Study note: `float64_t` is a struct with a `uint64_t v`, so code frequently reinterprets it through unions rather than relying on native FP semantics.
