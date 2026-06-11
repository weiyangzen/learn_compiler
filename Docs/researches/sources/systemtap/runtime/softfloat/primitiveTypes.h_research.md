# Research: sources/systemtap/runtime/softfloat/primitiveTypes.h

Source group: `group-007658-4766e00d9a56`
Grouped report: `Docs/researches/groups/group-007658-4766e00d9a56_research.md`

## `sources/systemtap/runtime/softfloat/primitiveTypes.h`
Defines endian-sensitive multiword integer structs and indexing macros used by SoftFloat’s manual big-integer routines. Important configuration is `LITTLEENDIAN` and optional `SOFTFLOAT_FAST_INT64`, which control layout of `struct uint128`, `struct uint64_extra`, and macros like `indexWord`, `indexMultiwordHi`, `wordIncr`. Integration role is foundational ABI for all multiword primitive math; any endian mismatch here would corrupt most FP operations.
