# Research: sources/lttng-ust/extras/abi/2.12/x86_64-pc-linux-gnu/liblttng-ust-log4j-jni.so.0.xml

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/lttng-ust/extras/abi/2.12/x86_64-pc-linux-gnu/liblttng-ust-log4j-jni.so.0.xml`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/lttng-ust/extras/abi/2.12/x86_64-pc-linux-gnu/liblttng-ust-log4j-jni.so.0.xml/chunk-0b9f3e0dc3df-00001-of-00002_research.md` |
| 2 | 262144-272638 | `Docs/researches/chunks/sources/lttng-ust/extras/abi/2.12/x86_64-pc-linux-gnu/liblttng-ust-log4j-jni.so.0.xml/chunk-0b9f3e0dc3df-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-0b9f3e0dc3df-00001-of-00002`

## `sources/lttng-ust/extras/abi/2.12/x86_64-pc-linux-gnu/liblttng-ust-log4j-jni.so.0.xml`

This is an ABI corpus XML for the x86_64 ELF shared object `liblttng-ust-log4j-jni.so.0`, generated from C99 source `liblttng-ust-java-agent/jni/log4j/lttng_ust_log4j.c`. It records exported ELF symbols, type layouts, JNI signatures, and dependent shared libraries for binary compatibility checking.

Important exported functions are the JNI entry points:

- `Java_org_lttng_ust_agent_log4j_LttngLog4jApi_tracepoint`
- `Java_org_lttng_ust_agent_log4j_LttngLog4jApi_tracepointWithContext`

Both return `void` and bridge Java Log4j data into native LTTng UST tracing. The basic `tracepoint` takes `JNIEnv*`, `jobject`, message/logger/class/method/file strings, line number, timestamp, log level, and thread name. The context variant adds two `jbyteArray` parameters: `context_info_entries` and `context_info_strings`.

Important exported variables are:

- `__tracepoint_lttng_log4j___event`, a `struct lttng_ust_tracepoint` object, size 56 bytes.
- `__tracepoint_provider_lttng_log4j`, an `int` provider reference, size 4 bytes.

The ABI includes key LTTng tracepoint structures from `include/lttng/tracepoint*.h`: `lttng_ust_tracepoint`, `lttng_ust_tracepoint_probe`, `lttng_ust_tracepoint_dlopen`, and `lttng_ust_tracepoint_destructors_syms`. These layouts are ABI-relevant because exported tracepoint globals embed or reference them. It also includes the full visible JNI surface from `/usr/lib/jvm/default/include/jni.h`, especially `JNINativeInterface_`, JNI primitive typedefs, object aliases, `jvalue`, `JNINativeMethod`, and `JavaVM` invoke interfaces.

Runtime dependencies recorded in `<elf-needed>` are `liblttng-ust-context-jni.so.0`, `liblttng-ust.so.0`, `liblttng-ust-tracepoint.so.0`, `librt.so.1`, `libdl.so.2`, `libnuma.so.1`, `liburcu-bp.so.6`, `liburcu-cds.so.6`, `libpthread.so.0`, `libc.so.6`, and the x86_64 dynamic loader. This places the library in the Java agent/JNI boundary while depending on LTTng UST, tracepoint registration, userspace RCU, NUMA, and libc threading/runtime support.

Integration role: this file is not implementation code; it is binary metadata for verifying that the Log4j JNI adapter’s exported ABI stays stable across builds or releases. The Java class `org.lttng.ust.agent.log4j.LttngLog4jApi` must match these native names and parameter signatures exactly for JNI resolution.

Risks and study notes: ABI drift in JNI function names, parameter order, or primitive widths would break Java/native linkage. Changes to exported tracepoint variable names or `lttng_ust_tracepoint` layout can affect tracing compatibility. The corpus is architecture- and toolchain-specific: it records `elf-amd-x86_64`, 64-bit pointer layouts, and JNI headers from `/usr/lib/jvm/default`, so comparisons across architectures or JDK header variants need care. This chunk ends mid-type-list, so only the visible declarations and function signatures should be treated as available evidence.

### Chunk 2: `chunk-0b9f3e0dc3df-00002-of-00002`

## `sources/lttng-ust/extras/abi/2.12/x86_64-pc-linux-gnu/liblttng-ust-log4j-jni.so.0.xml`

This chunk is the tail of an ABI corpus XML file for `liblttng-ust-log4j-jni.so.0` on `x86_64-pc-linux-gnu`. It contains `<function-type>` definitions used to describe callable ABI signatures, mainly JNI entry-table style function pointer types.

Important symbols are anonymous ABI type IDs `type-id-536` through `type-id-555`. They model JNI function signatures involving `JNIEnv*`, `jobject`, `jfieldID`, `jmethodID`, arrays, strings, primitive JNI typedefs, `__va_list_tag*`, `const jvalue*`, and generic `void*`. The visible signatures include setters for object fields, method invocation variants including variadic and `va_list` forms, array/string region accessors, weak reference deletion-like signatures, and generic pointer-returning accessors.

Dependencies are represented by referenced type IDs rather than local definitions in this chunk. Key referenced types include `JNIEnv*` (`type-id-293`), JNI object/reference typedefs such as `jobject`, `jstring`, `jarray`, `jweak`, primitive typedefs such as `jint`, `jlong`, `jfloat`, `jdouble`, `jshort`, `jsize`, and pointer forms such as `const char*`, `jshort*`, `jboolean*`, and `void*`.

Its integration role is ABI compatibility metadata. Tools comparing library ABI across versions can use these function-type records to verify that the JNI-facing binary interface still exposes compatible function pointer signatures for the target platform and LTTng-UST version `2.12`.

Risks are mostly metadata drift: wrong `type-id` references, missing variadic markers, incorrect constness, or mismatched JNI typedef sizes would cause ABI analysis to report false compatibility results or miss real ABI breaks. The chunk is platform-specific, so assumptions from other architectures should not be applied here.

Study notes: this is not implementation logic; it is generated or tool-oriented ABI description. Read comments beside each `<function-type>` as the human-readable signature, and treat the XML `type-id` links as the canonical machine-readable ABI graph.
