# Research: sources/perfetto/src/android_sdk/nativehelper/utils.h

Source group: `group-007482-2f4ef81cd275`
Grouped report: `Docs/researches/groups/group-007482-2f4ef81cd275_research.md`

## `sources/perfetto/src/android_sdk/nativehelper/utils.h`
Public-facing JNI convenience macros/utilities layered atop the scoped wrappers. Key items are `JniDefaultValue`, `GET_UTF_OR_RETURN`, and `CREATE_UTF_OR_RETURN`, which standardize early-return-on-exception patterns in JNI code. Integration role: heavily used by the Perfetto JNI layer for compact error handling. Study note: these macros hide control flow and depend on GNU statement-expression extensions.
