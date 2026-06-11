# Research: sources/lttng-ust/extras/abi/2.10/x86_64-pc-linux-gnu/liblttng-ust-log4j-jni.so.0.xml

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/lttng-ust/extras/abi/2.10/x86_64-pc-linux-gnu/liblttng-ust-log4j-jni.so.0.xml`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/lttng-ust/extras/abi/2.10/x86_64-pc-linux-gnu/liblttng-ust-log4j-jni.so.0.xml/chunk-9ba6670e7065-00001-of-00002_research.md` |
| 2 | 262144-270916 | `Docs/researches/chunks/sources/lttng-ust/extras/abi/2.10/x86_64-pc-linux-gnu/liblttng-ust-log4j-jni.so.0.xml/chunk-9ba6670e7065-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-9ba6670e7065-00001-of-00002`

## `sources/lttng-ust/extras/abi/2.10/x86_64-pc-linux-gnu/liblttng-ust-log4j-jni.so.0.xml`

This is an ABI corpus XML for `liblttng-ust-log4j-jni.so.0` on `elf-amd-x86_64`. It records the exported ELF symbols, shared-library dependencies, and C/JNI type information for the Log4j JNI bridge in LTTng-UST.

Purpose: ABI snapshot for binary compatibility checking of the Log4j Java agent JNI library. The source compilation unit is shown as `liblttng-ust-java-agent/jni/log4j/lttng_ust_log4j.c`, with related tracepoint declarations in `lttng_ust_log4j.h`.

Important exported symbols:
- `Java_org_lttng_ust_agent_log4j_LttngLog4jApi_tracepoint`
  - JNI native entry point at `lttng_ust_log4j.c:31`.
  - Parameters include `JNIEnv*`, `jobject`, message/logger/class/method/file/thread `jstring`s, `jint line_number`, `jlong timestamp`, and `jint loglevel`.
- `Java_org_lttng_ust_agent_log4j_LttngLog4jApi_tracepointWithContext`
  - JNI native entry point at `lttng_ust_log4j.c:66`.
  - Extends the basic tracepoint signature with `jbyteArray context_info_entries` and `jbyteArray context_info_strings`.
- `__tracepoint_lttng_log4j___event`
  - Global object symbol, size `56`, type `lttng_ust_tracepoint`.
- `__tracepoint_provider_lttng_log4j`
  - Global provider reference symbol, size `4`.
- `__tracepoints__disable_destructors`
  - Weak global object symbol, size `4`, from LTTng tracepoint support.

Declared runtime dependencies:
- `liblttng-ust-context-jni.so.0`
- `liblttng-ust.so.0`
- `liblttng-ust-tracepoint.so.0`
- `liburcu-bp.so.6`
- `liburcu-cds.so.6`
- `libpthread.so.0`
- `librt.so.1`
- `libdl.so.2`
- `libc.so.6`
- `ld-linux-x86-64.so.2`

Important ABI types visible:
- `struct lttng_ust_tracepoint_dlopen`, size `384` bits, contains function pointers for tracepoint registration, unregistration, RCU lock/unlock, and RCU dereference hooks.
- `struct lttng_ust_tracepoint`, size `448` bits, includes `name`, `state`, `probes`, `tracepoint_provider_ref`, `signature`, and `padding[16]`.
- `struct lttng_ust_tracepoint_probe`, size `128` bits, stores a probe function pointer plus opaque data.
- `struct JNINativeInterface_`, size `14912` bits, is fully expanded from `/usr/lib/jvm/default/include/jni.h`; the XML captures many JNI function-table slots and their offsets.
- JNI typedefs such as `JNIEnv`, `jobject`, `jstring`, `jbyteArray`, `jint`, `jlong`, and `jvalue` are included, tying the exported functions to the platform JVM headers used when this ABI was generated.

Integration role: this library is the native side of `org.lttng.ust.agent.log4j.LttngLog4jApi`. Java code loads this shared object and calls the exported JNI functions by their mangled names. Those functions feed Log4j event data into an LTTng UST tracepoint provider named `lttng_log4j`.

Risks and compatibility notes:
- The JNI function names and parameter order are ABI-critical; changing the Java native method signature would require matching native symbol/signature changes.
- The `tracepointWithContext` ABI depends on two `jbyteArray` buffers whose internal format is not visible in this chunk.
- The ABI snapshot embeds JVM header layout from `/usr/lib/jvm/default/include`; comparing against builds made with different JDK headers may produce noisy ABI diffs.
- LTTng tracepoint struct sizes and field offsets are part of this captured ABI and may affect compatibility checks across LTTng-UST versions.
- This is only chunk 1 of 2, so later function/type declarations may be present outside the provided view.

### Chunk 2: `chunk-9ba6670e7065-00002-of-00002`

## `sources/lttng-ust/extras/abi/2.10/x86_64-pc-linux-gnu/liblttng-ust-log4j-jni.so.0.xml`

This chunk is the tail of an ABI XML corpus for `liblttng-ust-log4j-jni.so.0` on `x86_64-pc-linux-gnu`. The visible content defines `function-type` entries only, mostly JNI callback/procedure signatures, then closes `</abi-instr>` and `</abi-corpus>`.

Important symbols are type IDs `type-id-535` through `type-id-551`. They describe C ABI-level function prototypes involving `JNIEnv*`, JNI object handles, arrays, strings, method/field IDs, primitive JNI typedefs, varargs, and pointer returns. Examples include setters/callers such as `void (JNIEnv*, jobject, jfieldID, jobject)`, array/string region operations such as `void (JNIEnv*, jshortArray, jsize, jsize, const jshort*)`, string release/copy style signatures using `const char*`, `const jchar*`, `char*`, and `jchar*`, and generic pointer-returning signatures like `void* (JNIEnv*, jarray, jboolean*)`.

Dependencies are represented by references to previously defined type IDs, not expanded in this chunk. Visible dependencies include JNI typedefs: `jobject`, `jfieldID`, `jmethodID`, `jshort`, `jobjectArray`, `jshortArray`, `jsize`, `jint`, `jstring`, `jweak`, `jarray`, `jboolean`, `jchar`, and `jvalue`, plus platform/C types such as `void*`, `char*`, `const char*`, `__va_list_tag*`, and variadic parameters.

The integration role is ABI compatibility description rather than executable logic. These entries likely support binary ABI comparison or validation for the JNI bridge library, recording exact function pointer shapes used by the exported/shared-object interface or embedded JNI tables. The `size-in-bits='64'` attribute on each function type is consistent across the visible entries and matters for the target architecture ABI model.

Risks are mostly ABI drift risks: changing JNI typedef resolution, pointer constness, variadic status, parameter order, or return type would alter these type records and may indicate binary incompatibility. Because this is only the final chunk, referenced type definitions and any actual function declarations are unavailable here, so symbol ownership and exported API names cannot be confirmed from the visible text alone.

Study notes: read these entries as normalized ABI metadata, not source declarations. The comments are useful human-readable summaries, while the authoritative links are the `type-id-*` references. For ABI review, compare function-type IDs and their parameter/return type IDs across versions, paying special attention to JNI pointer width, const qualifiers, varargs entries, and array/string buffer signatures.
