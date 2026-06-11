# Research: sources/perfetto/src/android_sdk/nativehelper/scoped_primitive_array.h

Source group: `group-007482-2f4ef81cd275`
Grouped report: `Docs/researches/groups/group-007482-2f4ef81cd275_research.md`

## `sources/perfetto/src/android_sdk/nativehelper/scoped_primitive_array.h`
Provides many scoped wrappers for primitive Java arrays: RO, RW, and critical variants. It mixes small-buffer stack copies for RO arrays with direct JNI element access for larger or RW paths. Integration role: general JNI ergonomics layer, though not visibly used in the provided Perfetto JNI sources. Risk: critical-array wrappers inherit JVM restrictions around `GetPrimitiveArrayCritical`.
