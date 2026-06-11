# Research: sources/lttng-ust/extras/abi/2.10/x86_64-pc-linux-gnu/liblttng-ust-java.so.0.xml

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/lttng-ust/extras/abi/2.10/x86_64-pc-linux-gnu/liblttng-ust-java.so.0.xml`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/lttng-ust/extras/abi/2.10/x86_64-pc-linux-gnu/liblttng-ust-java.so.0.xml/chunk-263b4d5f7b89-00001-of-00002_research.md` |
| 2 | 262144-273860 | `Docs/researches/chunks/sources/lttng-ust/extras/abi/2.10/x86_64-pc-linux-gnu/liblttng-ust-java.so.0.xml/chunk-263b4d5f7b89-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-263b4d5f7b89-00001-of-00002`

## `sources/lttng-ust/extras/abi/2.10/x86_64-pc-linux-gnu/liblttng-ust-java.so.0.xml`

This is an ABI corpus XML dump for `liblttng-ust-java.so.0` on `elf-amd-x86_64`. It records exported ELF symbols, dynamic library dependencies, source-level type information, and ABI-relevant declarations extracted from `liblttng-ust-java/LTTngUst.c` and related headers.

Purpose: preserve the public ABI surface of the LTTng UST Java bridge for compatibility checking. The library exposes JNI entry points used by `org.lttng.ust.LTTngUst` Java code to emit LTTng tracepoints.

Important exported function symbols:

- `Java_org_lttng_ust_LTTngUst_tracepointInt`
- `Java_org_lttng_ust_LTTngUst_tracepointIntInt`
- `Java_org_lttng_ust_LTTngUst_tracepointLong`
- `Java_org_lttng_ust_LTTngUst_tracepointLongLong`
- `Java_org_lttng_ust_LTTngUst_tracepointString`

These are JNI-native functions returning `void`. Each receives `JNIEnv*`, `jobject`, an event-name `jstring`, and one or two payload values depending on overload: `jint`, `jlong`, or `jstring`.

Important exported variable symbols:

- `__tracepoint_lttng_ust_java___int_event`
- `__tracepoint_lttng_ust_java___int_int_event`
- `__tracepoint_lttng_ust_java___long_event`
- `__tracepoint_lttng_ust_java___long_long_event`
- `__tracepoint_lttng_ust_java___string_event`
- `__tracepoint_provider_lttng_ust_java`
- weak `__tracepoints__disable_destructors`

The tracepoint objects are `lttng_ust_tracepoint` instances, each 56 bytes on this ABI. The provider reference is an exported `int`.

Dynamic dependencies:

- `libc.so.6`
- `ld-linux-x86-64.so.2`
- `liblttng-ust.so.0`
- `liblttng-ust-tracepoint.so.0`
- `librt.so.1`
- `libdl.so.2`
- `liburcu-bp.so.6`
- `liburcu-cds.so.6`
- `libpthread.so.0`

Key ABI types visible here include `lttng_ust_tracepoint`, `lttng_ust_tracepoint_probe`, `lttng_ust_tracepoint_dlopen`, the full JNI `JNINativeInterface_`, `JNIInvokeInterface_`, and JNI scalar/reference typedefs such as `jint`, `jlong`, `jstring`, `jobject`, and `JNIEnv`.

Integration role: this shared object bridges Java method calls into LTTng UST tracepoints. Java code loads the native library and calls the JNI symbols; the native side depends on LTTng UST tracepoint registration machinery and URCU libraries.

Risks and compatibility notes:

- JNI symbol names are ABI-sensitive; Java package/class/method renames would break linkage unless native registration changes.
- `jlong` maps to `long int` here, 64-bit on this platform; ABI differs on non-LP64 targets.
- The tracepoint struct layout and exported tracepoint variable sizes are part of the compatibility surface.
- The XML embeds build-environment paths such as `/usr/lib/jvm/default/include/jni.h`, which may affect reproducibility of ABI dumps.
- This is chunk 1 of 2, so later function-type declarations and closing corpus data are not visible here.

### Chunk 2: `chunk-263b4d5f7b89-00002-of-00002`

## `sources/lttng-ust/extras/abi/2.10/x86_64-pc-linux-gnu/liblttng-ust-java.so.0.xml`

This chunk is the tail of an ABI XML corpus for `liblttng-ust-java.so.0` on `x86_64-pc-linux-gnu`. It defines `function-type` entries inside `<abi-instr>`, ending with `</abi-corpus>`, so this file is likely consumed by ABI comparison/tooling rather than compiled directly.

Important visible symbols are type records `type-id-530` through `type-id-551`. They model JNI-style function signatures, including:

- Field setters: `void (JNIEnv*, jobject, jfieldID, jbyte|jchar|jdouble|jfloat|jint|jlong|jobject|jshort)`
- Method invocation forms: `void (JNIEnv*, jobject, jmethodID, __va_list_tag*)`, `const jvalue*`, and variadic `...`
- Object array setter: `void (JNIEnv*, jobjectArray, jsize, jobject)`
- Short array accessors/setters using `jshortArray`, `jshort*`, `const jshort*`, `jsize`, and `jint`
- String release/range operations involving `jstring`, `const char*`, `const jchar*`, `char*`, and `jchar*`
- Weak reference deletion-like signature: `void (JNIEnv*, jweak)`
- Raw pointer returns: `void* (JNIEnv*, jarray, jboolean*)`, `void* (JNIEnv*, jobject)`, and `void* (void*)`

Dependencies are represented entirely through referenced type IDs. The chunk depends on earlier XML definitions for JNI typedefs such as `JNIEnv*`, `jobject`, `jfieldID`, `jmethodID`, `jarray`, `jstring`, `jweak`, primitive JNI typedefs, pointer types, `__va_list_tag*`, and `void*`. Those definitions are not visible here, so their exact layouts cannot be assessed from this chunk alone.

Integration-wise, these records describe ABI-relevant callable shapes for Java/JNI interaction in the LTTng UST Java shared library. ABI tools can use the stable `type-id-*` graph to compare exported interfaces or internal function pointer table compatibility across versions/builds.

Risks and study notes:

- The variadic signature `type-id-539` is ABI-sensitive; calling convention mismatches are hard to detect at source level.
- Pointer-heavy JNI signatures make const-correctness and ownership important, especially string/array release functions.
- The XML is generated/structured data; manual edits would be risky unless made by the same ABI generation pipeline.
- Because this is only the final chunk, symbol names, exported function mappings, and referenced base type definitions are unavailable here.
