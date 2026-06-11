# Research: sources/lttng-ust/extras/abi/2.11/x86_64-pc-linux-gnu/liblttng-ust-context-jni.so.0.xml

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/lttng-ust/extras/abi/2.11/x86_64-pc-linux-gnu/liblttng-ust-context-jni.so.0.xml`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/lttng-ust/extras/abi/2.11/x86_64-pc-linux-gnu/liblttng-ust-context-jni.so.0.xml/chunk-e6a3ddab933d-00001-of-00002_research.md` |
| 2 | 262144-264704 | `Docs/researches/chunks/sources/lttng-ust/extras/abi/2.11/x86_64-pc-linux-gnu/liblttng-ust-context-jni.so.0.xml/chunk-e6a3ddab933d-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-e6a3ddab933d-00001-of-00002`

## `sources/lttng-ust/extras/abi/2.11/x86_64-pc-linux-gnu/liblttng-ust-context-jni.so.0.xml`

This XML is an ABI corpus for `liblttng-ust-context-jni.so.0` on `elf-amd-x86_64`. It records exported ELF symbols, linked shared-library dependencies, and C/JNI type layouts extracted from `liblttng-ust-java-agent/jni/common/lttng_ust_context.c` and `lttng_ust_context.h`. The chunk is a partial view and ends mid type definition.

Important exported symbols visible here:

- `Java_org_lttng_ust_agent_context_LttngContextApi_registerProvider`: global JNI function, returns `jlong`, parameters `JNIEnv *env`, `jobject jobj`, `jstring provider_name`; declared at `lttng_ust_context.c:340`.
- `Java_org_lttng_ust_agent_context_LttngContextApi_unregisterProvider`: global JNI function, returns `void`, parameters `JNIEnv *env`, `jobject jobj`, `jlong provider_ref`; declared at `lttng_ust_context.c:396`.
- `lttng_ust_context_info_tls`: global default-visible TLS variable of type `struct lttng_ust_jni_tls`, size `32` bytes, declared from `lttng_ust_context.h:31`.

ABI-relevant internal data layouts visible:

- `struct lttng_ust_jni_tls` is 256 bits / 32 bytes:
  - `ctx_entries`: pointer to `lttng_ust_jni_ctx_entry`
  - `ctx_entries_len`: `int32_t`
  - `ctx_strings`: `signed char *`
  - `ctx_strings_len`: `int32_t`
- `struct lttng_ust_jni_ctx_entry` is 104 bits, with:
  - `context_name_offset`: `int32_t`
  - `type`: `char`
  - `value`: anonymous 64-bit union
- The value union can represent Java/provider context values as `int32_t`, `int64_t`, `double`, `float`, byte, short, boolean, or string offset.

Runtime dependencies recorded by the ELF metadata include `liblttng-ust.so.0`, `liblttng-ust-tracepoint.so.0`, `liburcu-bp.so.6`, `liburcu-cds.so.6`, `libnuma.so.1`, `libpthread.so.0`, `libdl.so.2`, `librt.so.1`, `libc.so.6`, and the dynamic loader. This positions the library as a JNI bridge between Java LTTng context-provider APIs and native LTTng UST tracing/context infrastructure.

The ABI dump also embeds the platform JNI ABI from `/usr/lib/jvm/default/include/jni.h`, including `JNINativeInterface_`, `JNIInvokeInterface_`, `jvalue`, JNI primitive typedefs, object/reference typedefs, and many function-pointer signatures. Most of this is dependency surface from JNI headers rather than project-specific logic, but it matters for ABI comparison because pointer sizes, typedef mappings, and struct layouts are captured.

Risks and compatibility notes:

- The exported JNI symbol names encode the Java package/class/method names, so Java-side renames or signature changes would break native binding unless coordinated.
- `provider_ref` is passed as `jlong`; the ABI does not show what it represents, but changes to native handle size/ownership semantics would be compatibility-sensitive.
- `lttng_ust_context_info_tls` is default-visible TLS data. Its struct layout and symbol visibility are ABI surface; changing field order, widths, or visibility could affect external consumers or ABI checks.
- The packed-looking `lttng_ust_jni_ctx_entry` layout is only 104 bits with a `char` followed by a 64-bit union at bit offset 40, so alignment/packing assumptions are important when comparing compiler/platform outputs.
- This file is generated ABI metadata, not implementation source; behavioral details such as allocation, error handling, JNI exception behavior, and provider lifecycle are not visible in this chunk.

Study notes: treat this file as a baseline for binary compatibility of the JNI context library. The most important project-owned surfaces are the two JNI exports, the TLS context struct, and the context-entry/value encoding. The long JNI type section is useful mainly to verify that the ABI corpus was generated against a specific Linux x86_64 JNI header environment.

### Chunk 2: `chunk-e6a3ddab933d-00002-of-00002`

## `sources/lttng-ust/extras/abi/2.11/x86_64-pc-linux-gnu/liblttng-ust-context-jni.so.0.xml`

This chunk is the closing portion of an ABI corpus XML file for `liblttng-ust-context-jni.so.0`, specifically ABI type metadata for JNI-related function signatures on `x86_64-pc-linux-gnu`.

Important visible symbols are `function-type` entries `type-id-538` through `type-id-542`, all with `size-in-bits='64'`. They describe JNI callback/function pointer signatures such as:

- `void (JNIEnv*, jstring, jsize, jsize, char*)`
- `void (JNIEnv*, jstring, jsize, jsize, jchar*)`
- `void (JNIEnv*, jweak)`
- `void* (JNIEnv*, jarray, jboolean*)`
- `void* (JNIEnv*, jobject)`

The type IDs reference previously declared ABI types not visible in this chunk, including `JNIEnv*`, `jstring`, `jsize`, `char*`, `jchar*`, `jweak`, `jarray`, `jboolean*`, `jobject`, `void`, and `void*`.

Dependencies are implicit through JNI type definitions and the ABI XML schema/container structure: this fragment depends on earlier `type-id-*` declarations for primitive, pointer, and typedef resolution. It also depends on consumers that understand `<abi-corpus>`, `<abi-instr>`, `<function-type>`, `<parameter>`, and `<return>` elements, likely ABI comparison or introspection tooling.

Its integration role is ABI documentation/baseline data rather than executable source. These function signatures help encode the exported or referenced binary interface shape of the JNI context library, allowing tools to compare ABI compatibility across builds or versions.

Risks in this visible section are mostly ABI drift and type-resolution fragility. If any referenced `type-id-*` changes meaning elsewhere in the XML, these function signatures would be interpreted differently. Since this is only the file tail, the actual symbol names, containing declarations, and complete type graph are unavailable here.

Study notes: this chunk is useful for recognizing JNI ABI surface patterns: most functions take `JNIEnv*` as the first parameter, then JNI object/string/array handles, optional size parameters, and output buffers. The XML ends cleanly with `</abi-instr>` and `</abi-corpus>`, indicating this is the final fragment of the ABI corpus.
