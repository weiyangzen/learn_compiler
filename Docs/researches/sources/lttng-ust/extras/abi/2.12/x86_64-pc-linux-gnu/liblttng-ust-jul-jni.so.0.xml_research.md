# Research: sources/lttng-ust/extras/abi/2.12/x86_64-pc-linux-gnu/liblttng-ust-jul-jni.so.0.xml

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/lttng-ust/extras/abi/2.12/x86_64-pc-linux-gnu/liblttng-ust-jul-jni.so.0.xml`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/lttng-ust/extras/abi/2.12/x86_64-pc-linux-gnu/liblttng-ust-jul-jni.so.0.xml/chunk-5cdf32445227-00001-of-00002_research.md` |
| 2 | 262144-271644 | `Docs/researches/chunks/sources/lttng-ust/extras/abi/2.12/x86_64-pc-linux-gnu/liblttng-ust-jul-jni.so.0.xml/chunk-5cdf32445227-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-5cdf32445227-00001-of-00002`

## `sources/lttng-ust/extras/abi/2.12/x86_64-pc-linux-gnu/liblttng-ust-jul-jni.so.0.xml`

**Purpose:** ABI corpus XML for `liblttng-ust-jul-jni.so.0` on `elf-amd-x86_64`. It records exported ELF symbols, required shared libraries, and DWARF-derived C/JNI/LTTng type information for ABI tracking.

**Important symbols/configuration:** The visible exported function ABI consists of two JNI entry points: `Java_org_lttng_ust_agent_jul_LttngJulApi_tracepoint` and `Java_org_lttng_ust_agent_jul_LttngJulApi_tracepointWithContext`. Both return `void` and accept `JNIEnv*`, `jobject`, JUL log metadata strings, `jlong millis`, `jint log_level`, and `jint thread_id`; the context variant additionally accepts two `jbyteArray` parameters: `context_info_entries` and `context_info_strings`. Exported object symbols are `__tracepoint_lttng_jul___event` and `__tracepoint_provider_lttng_jul`.

**Dependencies:** ELF dependencies include `liblttng-ust-context-jni.so.0`, `liblttng-ust.so.0`, `liblttng-ust-tracepoint.so.0`, `liburcu-bp.so.6`, `liburcu-cds.so.6`, `libnuma.so.1`, `librt.so.1`, `libdl.so.2`, `libpthread.so.0`, `libc.so.6`, and the dynamic loader. The ABI data references JNI headers under `/usr/lib/jvm/default/include` and LTTng headers such as `include/lttng/tracepoint.h` and `include/lttng/tracepoint-types.h`.

**Integration role:** This file acts as a binary ABI baseline for the JUL Java agent JNI bridge. The source compilation unit is recorded as `liblttng-ust-java-agent/jni/jul/lttng_ust_jul.c`, with tracepoint declarations from `lttng_ust_jul.h`. It ties Java `org.lttng.ust.agent.jul.LttngJulApi` native methods to LTTng UST tracepoint provider state.

**Risks:** ABI compatibility is sensitive to JNI method signatures, exported symbol names, `lttng_ust_tracepoint` layout, and linked shared library versions. The XML embeds environment-specific JNI include paths and many generated JNI function table declarations, so diffs may be noisy if generated with a different JDK or platform. This chunk is partial, ending mid-type-definition, so later declarations or closing corpus metadata are not visible.

**Study notes:** Focus on the small public ABI surface: two JNI functions and two tracepoint globals. The large `JNINativeInterface_` and related function-type inventory mostly reflects standard JNI ABI, not library-specific behavior. For ABI review, compare exported ELF symbols, function parameter lists, tracepoint object sizes/layouts, and `elf-needed` dependencies before spending time on the repeated JNI table entries.

### Chunk 2: `chunk-5cdf32445227-00002-of-00002`

## `sources/lttng-ust/extras/abi/2.12/x86_64-pc-linux-gnu/liblttng-ust-jul-jni.so.0.xml`

This chunk is the tail of an ABI XML corpus for the x86_64 `liblttng-ust-jul-jni.so.0` binary. It contains `<function-type>` definitions only, then closes `</abi-instr>` and `</abi-corpus>`.

Important visible function type IDs are `type-id-538` through `type-id-555`. They describe JNI-style C function signatures using `JNIEnv*`, `jobject`, `jfieldID`, `jmethodID`, Java primitive typedefs, Java array/string/reference typedefs, and raw C pointers.

Notable signatures include:

- Field setters: `void (JNIEnv*, jobject, jfieldID, jlong|jobject|jshort)`
- Method calls: `void (JNIEnv*, jobject, jmethodID, ...)`, plus `__va_list_tag*` and `const jvalue*` variants
- Array/string operations involving `jshortArray`, `jobjectArray`, `jstring`, `jsize`, `jchar*`, `char*`
- Reference cleanup-like shape: `void (JNIEnv*, jweak)`
- Raw pointer returns: `void* (JNIEnv*, jarray, jboolean*)`, `void* (JNIEnv*, jobject)`, and `void* (void*)`

Dependencies are represented through unresolved `type-id-*` references defined elsewhere in the same XML file. The chunk depends on JNI type modeling, C pointer/const qualifiers, variadic calling conventions, and x86_64 pointer-size assumptions via `size-in-bits='64'`.

Integration-wise, this appears to be generated ABI metadata used for binary compatibility checking of the JUL JNI shared object. The function types are building blocks for exported symbols or function pointer fields defined elsewhere in the corpus.

Risks and study notes:

- This is a partial view: no named functions or exported symbols are visible here.
- Type IDs are local graph references; changing earlier typedefs can affect these signatures without changing this chunk.
- Variadic JNI signatures and `__va_list_tag*` are ABI-sensitive.
- Raw pointer return/parameter forms require exact constness and parameter ordering for ABI comparison.
- The file ending confirms this chunk completes the ABI corpus.
