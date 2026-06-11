# Research: sources/systemtap/runtime/softfloat/specialize.h

Source group: `group-007658-4766e00d9a56`
Grouped report: `Docs/researches/groups/group-007658-4766e00d9a56_research.md`

## `sources/systemtap/runtime/softfloat/specialize.h`
Supplies SoftFloat policy constants and NaN/overflow specialization for this build: default tininess mode, integer-overflow return values, `struct commonNaN`, default NaN payloads, signaling-NaN detectors, and NaN conversion/propagation prototypes. Integration role is defining architecture-independent exception/result policy for conversions and NaN handling. Risk is low, though `defaultNaNF64UI` is duplicated in the header.
