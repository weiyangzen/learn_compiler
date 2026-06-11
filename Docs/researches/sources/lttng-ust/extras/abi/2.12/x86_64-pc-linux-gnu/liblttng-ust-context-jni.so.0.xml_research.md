# Research: sources/lttng-ust/extras/abi/2.12/x86_64-pc-linux-gnu/liblttng-ust-context-jni.so.0.xml

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/lttng-ust/extras/abi/2.12/x86_64-pc-linux-gnu/liblttng-ust-context-jni.so.0.xml`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/lttng-ust/extras/abi/2.12/x86_64-pc-linux-gnu/liblttng-ust-context-jni.so.0.xml/chunk-7bfbf4cade55-00001-of-00002_research.md` |
| 2 | 262144-264704 | `Docs/researches/chunks/sources/lttng-ust/extras/abi/2.12/x86_64-pc-linux-gnu/liblttng-ust-context-jni.so.0.xml/chunk-7bfbf4cade55-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-7bfbf4cade55-00001-of-00002`

## `sources/lttng-ust/extras/abi/2.12/x86_64-pc-linux-gnu/liblttng-ust-context-jni.so.0.xml`

This chunk is an ABI XML corpus for `liblttng-ust-context-jni.so.0` on `elf-amd-x86_64`. It records exported ELF symbols, shared-library dependencies, type layouts, and JNI-facing function signatures for the LTTng UST Java context JNI bridge.

Important exported symbols visible here:

- `Java_org_lttng_ust_agent_context_LttngContextApi_registerProvider`
  - Native JNI entry point from `LttngContextApi.registerProvider`.
  - Signature: `jlong (JNIEnv *env, jobject jobj, jstring provider_name)`.
  - Declared from `liblttng-ust-java-agent/jni/common/lttng_ust_context.c:340`.
- `Java_org_lttng_ust_agent_context_LttngContextApi_unregisterProvider`
  - Native JNI entry point from `LttngContextApi.unregisterProvider`.
  - Signature: `void (JNIEnv *env, jobject jobj, jlong provider_ref)`.
  - Declared from `lttng_ust_context.c:396`.
- `lttng_ust_context_info_tls`
  - Exported TLS variable, ELF size `32`.
  - Type: `struct lttng_ust_jni_tls`.
  - Declared from `liblttng-ust-java-agent/jni/common/lttng_ust_context.h:31`.

Key ABI-relevant types:

- `struct lttng_ust_jni_tls`
  - Size: `256` bits.
  - Fields: `ctx_entries`, `ctx_entries_len`, `ctx_strings`, `ctx_strings_len`.
  - Acts as thread-local storage for context entry buffers and string storage.
- `struct lttng_ust_jni_ctx_entry`
  - Size: `104` bits in this ABI dump.
  - Fields: `context_name_offset`, `type`, and a value union.
  - Value union supports integer, long, double, float, byte, short, boolean, and string-offset representations.
- JNI ABI types are expanded from `/usr/lib/jvm/default/include/jni.h` and `linux/jni_md.h`, including `JNIEnv`, `JavaVM`, `jobject`, `jstring`, `jlong`, `jvalue`, and the full `JNINativeInterface_` vtable layout.

Runtime dependencies visible in `<elf-needed>`:

- LTTng/UST: `liblttng-ust.so.0`, `liblttng-ust-tracepoint.so.0`
- Userspace RCU: `liburcu-bp.so.6`, `liburcu-cds.so.6`
- System/runtime: `libc.so.6`, `ld-linux-x86-64.so.2`, `librt.so.1`, `libdl.so.2`, `libpthread.so.0`, `libnuma.so.1`

Integration role: this library is the native JNI boundary between Java code under `org.lttng.ust.agent.context.LttngContextApi` and the LTTng UST context-provider runtime. The exported JNI functions register and unregister context providers, while the exported TLS object carries per-thread context entry/string buffers for tracing context collection.

Risks and compatibility notes:

- The JNI function names are ABI contracts with the Java package/class/method names; Java-side renames or signature changes would break native lookup unless registration logic elsewhere compensates.
- The TLS variable is globally visible and layout-sensitive. Changing `lttng_ust_jni_tls` field order, widths, or alignment would be ABI-relevant.
- The context-entry structure is compact and stores a type tag plus union payload; consumers must interpret `type` consistently with the union member.
- This ABI is specific to 64-bit Linux x86_64 and the captured JNI header layout. Porting across architectures or JDK ABI variants may change pointer sizes, `jlong` representation, and vtable layout.
- Function bodies are not present in this chunk, so memory ownership, exception handling, provider lifetime rules, and validation behavior cannot be assessed from the visible XML alone.

### Chunk 2: `chunk-7bfbf4cade55-00002-of-00002`

## `sources/lttng-ust/extras/abi/2.12/x86_64-pc-linux-gnu/liblttng-ust-context-jni.so.0.xml`

This chunk is the tail of an ABI corpus XML file for `liblttng-ust-context-jni.so.0` on `x86_64-pc-linux-gnu`. It records ABI type metadata, specifically `function-type` entries associated with JNI-related call signatures.

Important visible symbols/configuration:

- `type-id-538`: `void (JNIEnv*, jstring, jsize, jsize, char*)`
- `type-id-539`: `void (JNIEnv*, jstring, jsize, jsize, jchar*)`
- `type-id-540`: `void (JNIEnv*, jweak)`
- `type-id-541`: `void* (JNIEnv*, jarray, jboolean*)`
- `type-id-542`: `void* (JNIEnv*, jobject)`
- Referenced JNI typedef/type IDs include `jstring`, `jsize`, `jweak`, `jarray`, `jobject`, `jboolean*`, `jchar*`, `char*`, and `JNIEnv*`.
- The corpus closes with `</abi-instr>` and `</abi-corpus>`, so this is the final part of the XML document.

Dependencies and integration role:

- The file depends on previously declared XML type IDs such as `type-id-289`, `type-id-266`, `type-id-252`, and others; this chunk only references them.
- It is ABI/binary-tooling metadata rather than executable source. Its likely role is to describe exported or reachable binary interface types for ABI comparison, validation, or compatibility tracking.
- The architecture/platform path indicates this metadata is specific to `x86_64-pc-linux-gnu` and LTTng-UST ABI version `2.12`.

Risks:

- Type IDs are positional/corpus-local references; this chunk cannot be interpreted fully without earlier definitions.
- Any mismatch between these signatures and the actual shared object ABI would affect ABI checking accuracy.
- JNI pointer-heavy signatures make constness, typedef resolution, and pointer width important for ABI consumers.

Study notes:

- This fragment is useful for understanding how JNI function signatures are represented in ABI XML.
- Pay attention to comments: they provide the human-readable signature while the XML encodes the machine-readable type references.
- Since the chunk only contains function type declarations and closing tags, there are no implementation details, tests, scripts, or build logic visible here.
