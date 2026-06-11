# Research: sources/lttng-ust/extras/abi/2.10/x86_64-pc-linux-gnu/liblttng-ust-context-jni.so.0.xml

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/lttng-ust/extras/abi/2.10/x86_64-pc-linux-gnu/liblttng-ust-context-jni.so.0.xml`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/lttng-ust/extras/abi/2.10/x86_64-pc-linux-gnu/liblttng-ust-context-jni.so.0.xml/chunk-c110005c83b4-00001-of-00002_research.md` |
| 2 | 262144-264666 | `Docs/researches/chunks/sources/lttng-ust/extras/abi/2.10/x86_64-pc-linux-gnu/liblttng-ust-context-jni.so.0.xml/chunk-c110005c83b4-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-c110005c83b4-00001-of-00002`

## `sources/lttng-ust/extras/abi/2.10/x86_64-pc-linux-gnu/liblttng-ust-context-jni.so.0.xml`

This is an ABI corpus XML for the x86_64 ELF shared object `liblttng-ust-context-jni.so.0`. It captures exported symbols, ELF dependencies, C/JNI type layouts, and function signatures generated from `liblttng-ust-java-agent/jni/common/lttng_ust_context.c` and `lttng_ust_context.h`.

Important exported ABI surface:

- Functions:
  - `Java_org_lttng_ust_agent_context_LttngContextApi_registerProvider(JNIEnv*, jobject, jstring) -> jlong`
  - `Java_org_lttng_ust_agent_context_LttngContextApi_unregisterProvider(JNIEnv*, jobject, jlong) -> void`
- Global TLS variable:
  - `lttng_ust_context_info_tls`, exported as a TLS symbol, size `32` bytes.
  - Type: `struct lttng_ust_jni_tls`, with `ctx_entries`, `ctx_entries_len`, `ctx_strings`, and `ctx_strings_len`.

Key internal ABI-relevant structures visible here:

- `struct lttng_ust_jni_tls` is `256` bits and stores per-thread context entry/string buffers plus their lengths.
- `struct lttng_ust_jni_ctx_entry` is `104` bits and contains:
  - `context_name_offset`
  - `type`
  - packed/unaligned-looking value union at bit offset `40`
- The anonymous value union supports integer, long, double, float, byte, short, boolean, and string-offset payloads.

Runtime/library dependencies recorded in `<elf-needed>`:

- `liblttng-ust.so.0`
- `liblttng-ust-tracepoint.so.0`
- `liburcu-bp.so.6`
- `liburcu-cds.so.6`
- `libpthread.so.0`
- `librt.so.1`
- `libdl.so.2`
- `libc.so.6`
- `ld-linux-x86-64.so.2`

Integration role: this library is the JNI bridge for Java class `org.lttng.ust.agent.context.LttngContextApi`, exposing provider registration/unregistration into native LTTng-UST context machinery. The returned `jlong` from `registerProvider` appears ABI-wise to be a native provider reference later passed to `unregisterProvider`.

Risks and study notes:

- The ABI is tightly coupled to JNI type definitions from `/usr/lib/jvm/default/include/jni.h`; JDK/header differences could affect generated ABI metadata.
- The `lttng_ust_jni_ctx_entry` layout is unusually compact: `type` at bit offset `32`, union at bit offset `40`, total size `104` bits. Any packing/alignment change would be ABI-significant.
- The exported TLS variable is part of the public ELF ABI, so changing `struct lttng_ust_jni_tls` layout can break consumers or ABI checks.
- This chunk is partial and ends inside JNI function-type declarations; do not assume later XML content beyond the visible exported symbols and type declarations.

### Chunk 2: `chunk-c110005c83b4-00002-of-00002`

## Chunk: `sources/lttng-ust/extras/abi/2.10/x86_64-pc-linux-gnu/liblttng-ust-context-jni.so.0.xml`

This chunk is the tail of an ABI XML corpus for the `liblttng-ust-context-jni.so.0` shared object on `x86_64-pc-linux-gnu`. It defines several `function-type` entries and then closes the `<abi-instr>` and `<abi-corpus>` elements.

Important visible symbols/configuration are type IDs `type-id-538` through `type-id-542`, each describing a JNI-related C function signature:

- `type-id-538`: `void (JNIEnv*, jstring, jsize, jsize, char*)`
- `type-id-539`: `void (JNIEnv*, jstring, jsize, jsize, jchar*)`
- `type-id-540`: `void (JNIEnv*, jweak)`
- `type-id-541`: `void* (JNIEnv*, jarray, jboolean*)`
- `type-id-542`: `void* (JNIEnv*, jobject)`

Dependencies are expressed through previously defined type IDs, not expanded in this chunk. The visible dependencies include JNI types such as `JNIEnv*`, `jstring`, `jsize`, `jchar*`, `jweak`, `jarray`, `jboolean*`, and `jobject`, plus C pointer/void types.

The integration role is ABI modeling: these entries likely support ABI comparison or compatibility checks for the JNI-facing LTTng UST context library. Since the file is architecture- and version-specific, it is relevant to binary compatibility tooling rather than runtime source logic.

Risks and study notes:

- This is only a partial tail view; referenced type IDs such as `type-id-289`, `type-id-266`, and `type-id-252` are not defined here.
- The chunk contains no exported function names, only reusable function type signatures.
- ABI stability depends on these signatures matching the actual shared object and JNI headers used for this platform/version.
- Pointer-heavy JNI signatures make type alias correctness important; a mismatch in typedef resolution could affect ABI diff results.
