# Research: sources/lttng-ust/extras/abi/2.11/x86_64-pc-linux-gnu/liblttng-ust-jul-jni.so.0.xml

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/lttng-ust/extras/abi/2.11/x86_64-pc-linux-gnu/liblttng-ust-jul-jni.so.0.xml`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/lttng-ust/extras/abi/2.11/x86_64-pc-linux-gnu/liblttng-ust-jul-jni.so.0.xml/chunk-bb8ae155794e-00001-of-00002_research.md` |
| 2 | 262144-271644 | `Docs/researches/chunks/sources/lttng-ust/extras/abi/2.11/x86_64-pc-linux-gnu/liblttng-ust-jul-jni.so.0.xml/chunk-bb8ae155794e-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-bb8ae155794e-00001-of-00002`

## `sources/lttng-ust/extras/abi/2.11/x86_64-pc-linux-gnu/liblttng-ust-jul-jni.so.0.xml`

Partial ABI XML corpus for `liblttng-ust-jul-jni.so.0`, targeting `elf-amd-x86_64`. It appears to be a libabigail-style ABI snapshot for the LTTng-UST Java Util Logging JNI library, generated from `liblttng-ust-java-agent/jni/jul/lttng_ust_jul.c`.

Purpose: records exported ELF symbols, shared-library dependencies, type layouts, and native function signatures for ABI comparison/regression tracking.

Important exported function symbols:

- `Java_org_lttng_ust_agent_jul_LttngJulApi_tracepoint`
  - Native JNI entry point at `lttng_ust_jul.c:31`.
  - Signature: `void (JNIEnv*, jobject, jstring msg, jstring logger_name, jstring class_name, jstring method_name, jlong millis, jint log_level, jint thread_id)`.
- `Java_org_lttng_ust_agent_jul_LttngJulApi_tracepointWithContext`
  - Native JNI entry point at `lttng_ust_jul.c:59`.
  - Extends the base tracepoint call with `jbyteArray context_info_entries` and `jbyteArray context_info_strings`.

Important exported variable symbols:

- `__tracepoint_lttng_jul___event`
  - `lttng_ust_tracepoint`, size `56` bytes.
  - Declared from `liblttng-ust-java-agent/jni/jul/lttng_ust_jul.h:30`.
- `__tracepoint_provider_lttng_jul`
  - `int`, size `4` bytes.
  - Same header location.

Dependencies listed in `<elf-needed>`:

- LTTng-specific: `liblttng-ust-context-jni.so.0`, `liblttng-ust.so.0`, `liblttng-ust-tracepoint.so.0`
- Runtime/system: `libc.so.6`, `ld-linux-x86-64.so.2`, `librt.so.1`, `libdl.so.2`, `libnuma.so.1`, `libpthread.so.0`
- Userspace RCU: `liburcu-bp.so.6`, `liburcu-cds.so.6`

Important ABI types visible:

- `lttng_ust_tracepoint`
  - Size `448` bits.
  - Fields include `name`, `state`, `probes`, `tracepoint_provider_ref`, `signature`, and `padding[16]`.
- `lttng_ust_tracepoint_probe`
  - Size `128` bits.
  - Fields: function pointer `func`, `void *data`.
- `lttng_ust_tracepoint_dlopen`
  - Holds dynamic tracepoint registration/unregistration and RCU function pointers.
- `lttng_ust_tracepoint_destructors_syms`
  - Holds destructor-related tracepoint state/function hooks.
- `JNINativeInterface_`
  - Full JNI function table layout from `/usr/lib/jvm/default/include/jni.h`.
  - Size shown as `14912` bits, meaning this ABI snapshot is sensitive to the JDK headers used during generation.
- JNI typedefs such as `JNIEnv`, `jobject`, `jstring`, `jbyteArray`, `jlong`, `jint`, `jvalue`, `JavaVM`.

Integration role: this file is not implementation code itself; it is ABI metadata for the JUL JNI shared object. It documents the native bridge between Java class `org.lttng.ust.agent.jul.LttngJulApi` and LTTng-UST tracepoint emission. It likely serves ABI validation for LTTng-UST 2.11 on `x86_64-pc-linux-gnu`.

Risks and compatibility notes:

- ABI is platform-specific: `x86_64`, 64-bit pointer sizes, ELF Linux.
- Snapshot depends on generated debug/type info from `/usr/lib/jvm/default/include/jni.h`; changing JDK headers could create noisy ABI diffs even if the library’s own source is stable.
- Exported tracepoint variables are part of the observed ELF ABI, so tracepoint structure layout changes can affect compatibility.
- The chunk is incomplete and ends mid-function-type listing, so later declarations, XML closure, and any additional metadata are not visible.
- No C function bodies are present, so memory management behavior for JNI strings/byte arrays cannot be assessed from this chunk.

Study notes:

- Start from the two JNI exports; they are the meaningful callable ABI surface.
- Treat the long `JNINativeInterface_` section as environment-derived type expansion rather than application logic.
- For ABI review, compare exported symbols and the two JNI function signatures first, then tracepoint object layout and shared-library dependency changes.

### Chunk 2: `chunk-bb8ae155794e-00002-of-00002`

## `sources/lttng-ust/extras/abi/2.11/x86_64-pc-linux-gnu/liblttng-ust-jul-jni.so.0.xml`

This chunk is the tail of an ABI XML corpus for `liblttng-ust-jul-jni.so.0` on `x86_64-pc-linux-gnu`. The visible content defines JNI-related function pointer types, ending the `<abi-instr>` and `<abi-corpus>` document.

Important visible symbols are ABI type IDs `type-id-538` through `type-id-555`, plus a partial preceding function type. They describe `function-type` entries with `size-in-bits='64'`, mostly JNI signatures using `JNIEnv*`, `jobject`, `jfieldID`, `jmethodID`, arrays, strings, primitive JNI typedefs, and pointer returns. Notable patterns include field setters such as `void (JNIEnv*, jobject, jfieldID, jlong)`, method call variants with `__va_list_tag*`, `const jvalue*`, and variadic `...`, array/string region accessors, weak reference deletion, raw array element access returning `void*`, and a generic `void* (void*)`.

Dependencies visible here are JNI ABI types: `JNIEnv*`, `jobject`, `jfieldID`, `jmethodID`, `jvalue`, `jarray`, `jstring`, `jweak`, JNI primitive typedefs, and C pointer types. The XML relies on cross-referenced `type-id-*` definitions that are outside this chunk, so the concrete typedef layouts are not visible here.

Integration role: this file appears to preserve ABI metadata for the LTTng UST JUL JNI shared object. These function-type records are likely used by ABI comparison or compatibility tooling to detect changes in exported/native signatures across builds or releases.

Risks: type IDs are opaque without the earlier corpus definitions, so this chunk alone cannot validate whether typedefs resolve correctly. Variadic and `va_list` JNI call signatures are ABI-sensitive on x86_64. Pointer constness, JNI primitive widths, and array/string buffer ownership conventions matter for compatibility and tooling accuracy.

Study notes: read these entries as canonical ABI signatures, not implementation logic. The final generic `void* (void*)` may correspond to callback/thread-style C ABI usage, but its consumer is not visible. The closing tags indicate this is the final chunk of the XML corpus.
