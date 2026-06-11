# Research: sources/lttng-ust/extras/abi/2.9/x86_64-pc-linux-gnu/liblttng-ust-log4j-jni.so.0.xml

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/lttng-ust/extras/abi/2.9/x86_64-pc-linux-gnu/liblttng-ust-log4j-jni.so.0.xml`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/lttng-ust/extras/abi/2.9/x86_64-pc-linux-gnu/liblttng-ust-log4j-jni.so.0.xml/chunk-f525d99af5ec-00001-of-00002_research.md` |
| 2 | 262144-270916 | `Docs/researches/chunks/sources/lttng-ust/extras/abi/2.9/x86_64-pc-linux-gnu/liblttng-ust-log4j-jni.so.0.xml/chunk-f525d99af5ec-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-f525d99af5ec-00001-of-00002`

## `sources/lttng-ust/extras/abi/2.9/x86_64-pc-linux-gnu/liblttng-ust-log4j-jni.so.0.xml`

This chunk is an ABI corpus XML snapshot for the 64-bit ELF shared object `liblttng-ust-log4j-jni.so.0`. It records exported ELF symbols, dynamic library dependencies, and debug-derived C/JNI/LTTng type information from `liblttng-ust-java-agent/jni/log4j/lttng_ust_log4j.c`.

Important exported function symbols are the JNI entry points:

- `Java_org_lttng_ust_agent_log4j_LttngLog4jApi_tracepoint`
- `Java_org_lttng_ust_agent_log4j_LttngLog4jApi_tracepointWithContext`

Both are global/default-visible C functions returning `void`. The first accepts `JNIEnv*`, `jobject`, multiple `jstring` log metadata fields, `jint line_number`, `jlong timestamp`, `jint loglevel`, and `jstring thread_name`. The second extends that ABI with two `jbyteArray` parameters: `context_info_entries` and `context_info_strings`.

The exported variable symbols show this library also defines an LTTng tracepoint provider:

- `__tracepoint_lttng_log4j___event`, an `lttng_ust_tracepoint` object of size 56 bytes
- `__tracepoint_provider_lttng_log4j`, an `int`
- `__tracepoints__disable_destructors`, weak/default-visible `int`

Runtime dependencies include `liblttng-ust-context-jni.so.0`, `liblttng-ust.so.0`, `liblttng-ust-tracepoint.so.0`, `liburcu-bp.so.6`, `liburcu-cds.so.6`, `libpthread.so.0`, `librt.so.1`, `libdl.so.2`, `libc.so.6`, and the x86-64 dynamic loader. This places the artifact at the boundary between Java Log4j instrumentation, JNI, LTTng-UST tracepoint registration, and userspace RCU.

The ABI-relevant structures visible here include `lttng_ust_tracepoint`, `lttng_ust_tracepoint_probe`, and `lttng_ust_tracepoint_dlopen`. Their recorded layout matters: pointer-sized fields are 64-bit, `lttng_ust_tracepoint` is 448 bits with fields for `name`, `state`, `probes`, provider ref, signature, and 16 bytes of padding. The XML also embeds a large `JNINativeInterface_` layout from `/usr/lib/jvm/default/include/jni.h`, making this ABI sensitive to JNI header layout and target platform assumptions.

Integration role: this file is likely used as an ABI baseline for compatibility checking of the Log4j JNI agent library in LTTng-UST 2.9 on `x86_64-pc-linux-gnu`. It captures the public native surface Java code binds to, plus tracepoint-provider globals consumed by LTTng runtime registration.

Risks and study notes:

- The Java native method names encode the Java package/class/method signature; changing Java package names or native method signatures would break symbol lookup unless compatibility glue is added.
- The `tracepointWithContext` ABI depends on the exact ordering and types of Java log fields and context byte arrays.
- Global tracepoint symbols are part of the observable ABI; renaming the provider/event or altering tracepoint structure layout can affect consumers and ABI checks.
- The chunk is partial; later function-type entries and any closing corpus metadata are not visible, so notes should not assume the complete XML contents beyond this excerpt.

### Chunk 2: `chunk-f525d99af5ec-00002-of-00002`

## `sources/lttng-ust/extras/abi/2.9/x86_64-pc-linux-gnu/liblttng-ust-log4j-jni.so.0.xml`

This chunk is the tail of an ABI XML corpus for `liblttng-ust-log4j-jni.so.0` on `x86_64-pc-linux-gnu`. It contains `<function-type>` declarations, not executable source logic. The visible entries define ABI-level function signatures using internal `type-id-*` references and then close `</abi-instr>` and `</abi-corpus>`.

Important visible symbols are function type IDs `type-id-535` through `type-id-551`, covering JNI-oriented signatures such as:

- `void (JNIEnv*, jobject, jfieldID, jobject)`
- `void (JNIEnv*, jobject, jmethodID, __va_list_tag*)`
- `void (JNIEnv*, jobject, jmethodID, const jvalue*)`
- `void (JNIEnv*, jobject, jmethodID, ...)`
- array/string access forms involving `jshortArray`, `jobjectArray`, `jstring`, `jsize`, `jshort*`, `jchar*`, and `char*`
- weak reference cleanup-like shape: `void (JNIEnv*, jweak)`
- pointer-returning forms: `void* (JNIEnv*, jarray, jboolean*)`, `void* (JNIEnv*, jobject)`, and `void* (void*)`

Dependencies are represented through referenced ABI types rather than included definitions in this chunk. The file depends on JNI type modeling: `JNIEnv*`, `jobject`, `jfieldID`, `jmethodID`, `jarray`, `jobjectArray`, `jshortArray`, `jstring`, `jweak`, `jvalue`, and primitive typedefs such as `jint`, `jsize`, `jshort`, `jchar`, and `jboolean`. It also references C ABI types like `void*`, `const char*`, and `__va_list_tag*`.

Its integration role is ABI/binary tooling support: this XML records callable type shapes for a JNI-related shared object so compatibility tools can compare exported ABI structure across builds or versions. The path under `extras/abi/2.9/...` suggests this is versioned ABI reference data for the LTTng UST Log4j JNI library.

Main risks in this chunk are ABI drift and type-reference consistency. The visible function types rely on definitions outside the chunk, so broken or changed `type-id-*` targets would affect interpretation. The variadic JNI signature is also ABI-sensitive because calling convention and argument promotion must match exactly. Pointer-returning JNI accessors imply ownership/lifetime rules, but those rules are not encoded here.

Study notes: treat this as generated ABI metadata, not hand-written implementation. The useful facts are the exact signatures, type IDs, architecture path, and corpus closure. Do not infer behavior of the Log4j JNI bridge from this chunk alone; only the exposed type shapes are visible.
