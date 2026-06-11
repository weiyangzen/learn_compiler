# Research: sources/lttng-ust/extras/abi/2.11/x86_64-pc-linux-gnu/liblttng-ust-log4j-jni.so.0.xml

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/lttng-ust/extras/abi/2.11/x86_64-pc-linux-gnu/liblttng-ust-log4j-jni.so.0.xml`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/lttng-ust/extras/abi/2.11/x86_64-pc-linux-gnu/liblttng-ust-log4j-jni.so.0.xml/chunk-f44c106a4086-00001-of-00002_research.md` |
| 2 | 262144-272638 | `Docs/researches/chunks/sources/lttng-ust/extras/abi/2.11/x86_64-pc-linux-gnu/liblttng-ust-log4j-jni.so.0.xml/chunk-f44c106a4086-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-f44c106a4086-00001-of-00002`

## `sources/lttng-ust/extras/abi/2.11/x86_64-pc-linux-gnu/liblttng-ust-log4j-jni.so.0.xml`

This is an ABI corpus XML dump for `liblttng-ust-log4j-jni.so.0`, targeting `elf-amd-x86_64`. It records exported ELF symbols, needed shared libraries, and debug-derived C/JNI/LTTng type information for the Log4j JNI bridge in LTTng-UST 2.11.

Important exported function symbols are the JNI entry points:

- `Java_org_lttng_ust_agent_log4j_LttngLog4jApi_tracepoint`
- `Java_org_lttng_ust_agent_log4j_LttngLog4jApi_tracepointWithContext`

Both are globally visible, defined functions. The first accepts standard Log4j event fields: `JNIEnv*`, `jobject`, message, logger name, class name, method name, file name, line number, timestamp, log level, and thread name. The second adds two `jbyteArray` parameters, `context_info_entries` and `context_info_strings`, indicating support for passing serialized context data alongside the log event.

Important exported variable symbols are:

- `__tracepoint_lttng_log4j___event`, a `lttng_ust_tracepoint` object of size 56 bytes.
- `__tracepoint_provider_lttng_log4j`, an `int` provider reference of size 4 bytes.

The ABI includes LTTng tracepoint structures from `../../../include/lttng/tracepoint.h` and `tracepoint-types.h`, notably `lttng_ust_tracepoint`, `lttng_ust_tracepoint_probe`, `lttng_ust_tracepoint_dlopen`, and `lttng_ust_tracepoint_destructors_syms`. These define the binary layout used for runtime tracepoint registration, probe dispatch, RCU hooks, and destructor handling.

Dependencies recorded under `<elf-needed>` show this library integrates with both JNI-facing and LTTng runtime components:

- `liblttng-ust-context-jni.so.0`
- `liblttng-ust.so.0`
- `liblttng-ust-tracepoint.so.0`
- `liburcu-bp.so.6`
- `liburcu-cds.so.6`
- `libnuma.so.1`
- System/runtime libraries: `libc`, `ld-linux`, `librt`, `libdl`, `libpthread`

The large `JNINativeInterface_` and `JNIInvokeInterface_` sections are ABI type metadata from `/usr/lib/jvm/default/include/jni.h`. They matter because the JNI functions expose Java-native ABI boundaries, but most of the listed JNI function-table members are dependency type information rather than project-specific implementation.

Integration role: this shared object is the native Log4j bridge loaded by Java code under `org.lttng.ust.agent.log4j.LttngLog4jApi`. It converts Java Log4j event data into LTTng-UST tracepoints through the `lttng_log4j` provider.

Risks and compatibility notes:

- JNI symbol names are ABI-critical; Java package/class/method renames would break native loading unless matching exports are preserved.
- Parameter ordering and primitive widths matter: `jint` is 32-bit, `jlong` is 64-bit, and object/string parameters are opaque JNI references.
- The tracepoint object layout is ABI-sensitive: `lttng_ust_tracepoint` is 448 bits with fields for `name`, `state`, `probes`, provider ref, `signature`, and 16 bytes of padding.
- Runtime compatibility depends on the listed sonames, especially LTTng-UST, URCU, and the companion context JNI library.
- This is a partial chunk; later XML may include additional function-type definitions or closing metadata not visible here.

### Chunk 2: `chunk-f44c106a4086-00002-of-00002`

## `sources/lttng-ust/extras/abi/2.11/x86_64-pc-linux-gnu/liblttng-ust-log4j-jni.so.0.xml`

This chunk is the tail of an ABI XML corpus for `liblttng-ust-log4j-jni.so.0` on `x86_64-pc-linux-gnu`. The visible content consists entirely of `<function-type>` declarations inside `<abi-instr>`, ending with `</abi-corpus>`.

Purpose: it records binary-interface type information, likely for ABI comparison or compatibility tracking. The visible definitions describe JNI-related function pointer signatures, not executable logic.

Important symbols/configuration:
- Function type IDs `type-id-536` through `type-id-555`.
- All visible function types have `size-in-bits='64'`, matching the x86_64 target.
- Most signatures use JNI concepts: `JNIEnv*`, `jobject`, `jfieldID`, `jmethodID`, `jarray`, `jstring`, primitive JNI typedefs, and array pointer types.
- `type-id-543` is variadic: `void (JNIEnv*, jobject, jmethodID, ...)`.
- `type-id-555` is a generic callback-like shape: `void* (void*)`.

Dependencies:
- Depends on earlier XML type definitions referenced by ID, such as `type-id-293` for `JNIEnv*`, `type-id-252` for `jobject`, and `type-id-20` for `void`.
- Depends conceptually on JNI ABI type definitions, including `jint`, `jlong`, `jfloat`, `jdouble`, `jshort`, `jchar`, `jboolean`, and JNI object/array handles.

Integration role:
- This file likely serves as an ABI baseline for the JNI Log4j integration library in LTTng-UST.
- The visible function types correspond to JNI environment operations such as setting object fields, invoking object methods, accessing arrays, handling strings, and weak references.
- The closing tags indicate this is the final chunk of a complete ABI corpus document.

Risks:
- Type IDs are positional/corpus-local references; this chunk alone cannot verify the actual definitions behind those IDs.
- ABI compatibility depends on exact typedef widths and pointer shapes defined earlier in the file.
- Variadic function type `type-id-543` is especially ABI-sensitive because call conventions and argument promotion rules matter.
- JNI pointer and array signatures must remain consistent with the platform JDK headers used to generate the corpus.

Study notes:
- Treat this as generated ABI metadata, not hand-authored source.
- The main thing to inspect here is signature stability, especially return type IDs and parameter ordering.
- For full interpretation, earlier chunks are required to map each `type-id-*` reference to concrete structs, typedefs, and pointer types.
