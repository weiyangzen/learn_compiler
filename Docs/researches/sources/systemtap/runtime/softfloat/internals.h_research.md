# Research: sources/systemtap/runtime/softfloat/internals.h

Source group: `group-007658-4766e00d9a56`
Grouped report: `Docs/researches/groups/group-007658-4766e00d9a56_research.md`

## `sources/systemtap/runtime/softfloat/internals.h`
Internal SoftFloat declarations/macros for unpacking/packing 32/64-bit FP encodings and selecting mul-add behavior. Important items are `union ui32_f32`, `union ui64_f64`, `sign/exp/frac/pack` macros, `struct exp16_sig32/64`, and prototypes for core rounding/normalization functions. Integration role is the private ABI between `softfloat.c` and primitive helpers; risk is heavy macro use and dual paths for `SOFTFLOAT_FAST_INT64`.
