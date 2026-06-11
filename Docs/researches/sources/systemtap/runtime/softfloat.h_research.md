# Research: sources/systemtap/runtime/softfloat.h

Source group: `group-007658-4766e00d9a56`
Grouped report: `Docs/researches/groups/group-007658-4766e00d9a56_research.md`

## `sources/systemtap/runtime/softfloat.h`
Public header for the embedded SoftFloat subset used by the runtime. It exports thread-local FP mode/flag variables, rounding/tininess/exception enums, conversion APIs, double-precision arithmetic/comparison functions, and `f32_to_f64`. Integration role is the stable front door for SystemTap code that needs deterministic software floating point; risk is that only a subset of SoftFloat is surfaced, so internal assumptions from `softfloat.c` matter.
