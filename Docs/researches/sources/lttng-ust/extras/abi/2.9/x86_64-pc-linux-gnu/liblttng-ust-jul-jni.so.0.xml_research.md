# Research: sources/lttng-ust/extras/abi/2.9/x86_64-pc-linux-gnu/liblttng-ust-jul-jni.so.0.xml

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/lttng-ust/extras/abi/2.9/x86_64-pc-linux-gnu/liblttng-ust-jul-jni.so.0.xml`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/lttng-ust/extras/abi/2.9/x86_64-pc-linux-gnu/liblttng-ust-jul-jni.so.0.xml/chunk-f04e7162d382-00001-of-00002_research.md` |
| 2 | 262144-269922 | `Docs/researches/chunks/sources/lttng-ust/extras/abi/2.9/x86_64-pc-linux-gnu/liblttng-ust-jul-jni.so.0.xml/chunk-f04e7162d382-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-f04e7162d382-00001-of-00002`

## `sources/lttng-ust/extras/abi/2.9/x86_64-pc-linux-gnu/liblttng-ust-jul-jni.so.0.xml`

**Purpose:** ABI description for `liblttng-ust-jul-jni.so.0`, an x86_64 ELF shared library exposing JNI entry points for the LTTng UST Java Util Logging (JUL) agent. The XML records exported ELF symbols, dynamic dependencies, C/JNI type layouts, and function signatures for ABI comparison/tooling.

**Important symbols/configuration:**
- ABI corpus: `architecture='elf-amd-x86_64'`, `soname='liblttng-ust-jul-jni.so.0'`.
- Build/source origin in ABI metadata: `lttng_ust_jul.c`, compile directory `liblttng-ust-java-agent/jni/jul`, language `LANG_C99`.
- Exported JNI functions:
  - `Java_org_lttng_ust_agent_jul_LttngJulApi_tracepoint`
  - `Java_org_lttng_ust_agent_jul_LttngJulApi_tracepointWithContext`
- Exported tracepoint variables:
  - `__tracepoint_lttng_jul___event`
  - `__tracepoint_provider_lttng_jul`
  - weak `__tracepoints__disable_destructors`
- Visible JNI signatures show `tracepoint` accepts `JNIEnv*`, `jobject`, four `jstring` values (`msg`, `logger_name`, `class_name`, `method_name`), `jlong millis`, `jint log_level`, and `jint thread_id`.
- `tracepointWithContext` extends that with two `jbyteArray` parameters: `context_info_entries` and `context_info_strings`.

**Dependencies:** ELF-needed libraries include LTTng UST components (`liblttng-ust.so.0`, `liblttng-ust-tracepoint.so.0`, `liblttng-ust-context-jni.so.0`), userspace RCU libraries (`liburcu-bp.so.6`, `liburcu-cds.so.6`), and system runtime libraries (`libc`, `ld-linux`, `librt`, `libdl`, `libpthread`).

**Integration role:** This file is ABI/binary-tooling input for validating the native JUL JNI bridge. It ties Java class `org.lttng.ust.agent.jul.LttngJulApi` to native LTTng tracepoint emission and documents how the library participates in LTTng tracepoint registration through `lttng_ust_tracepoint`, `lttng_ust_tracepoint_probe`, and `lttng_ust_tracepoint_dlopen`.

**Risks:**
- JNI method names and parameter order are ABI-sensitive; Java-side native declarations must match exactly.
- The ABI is x86_64-specific: pointer size, `jlong` layout, struct sizes, and offsets are captured for this platform.
- The XML embeds layouts from `/usr/lib/jvm/default/include/jni.h`; changing JDK headers/toolchain can alter generated ABI metadata.
- Tracepoint structs include fixed offsets and padding; LTTng header changes may cause ABI drift.
- This chunk is partial and cuts off during JNI function-type declarations, so later declarations or closing metadata are not visible here.

**Study notes:** Focus first on the two exported JNI functions and three tracepoint symbols; the large `JNINativeInterface_` section is mostly generated ABI surface from JNI headers. The useful repository-specific linkage visible here is the mapping from `lttng_ust_jul.c`/`lttng_ust_jul.h` to JUL tracepoint exports and the extra context byte-array path in `tracepointWithContext`.

### Chunk 2: `chunk-f04e7162d382-00002-of-00002`

## `sources/lttng-ust/extras/abi/2.9/x86_64-pc-linux-gnu/liblttng-ust-jul-jni.so.0.xml`

This chunk is the tail of an ABI XML corpus for `liblttng-ust-jul-jni.so.0` on `x86_64-pc-linux-gnu`. It records function type signatures, likely generated from binary/debug metadata for ABI comparison or compatibility tracking.

Important visible symbols are anonymous ABI `function-type` entries `type-id-537` through `type-id-551`. They model JNI-related call shapes, including:

- `void (JNIEnv*, jobject, jmethodID, __va_list_tag*)`
- `void (JNIEnv*, jobject, jmethodID, const jvalue*)`
- `void (JNIEnv*, jobject, jmethodID, ...)`
- array/string access and release functions involving `jshortArray`, `jobjectArray`, `jstring`, `jchar*`, `char*`, and `jboolean*`
- weak/global object handling: `void (JNIEnv*, jweak)`
- generic pointer-returning JNI accessors: `void* (JNIEnv*, jarray, jboolean*)`, `void* (JNIEnv*, jobject)`
- a plain C callback-like signature: `void* (void*)`

The dependencies are expressed entirely through referenced XML type IDs, such as `type-id-291` for `JNIEnv*`, `type-id-250` for `jobject`, `type-id-256` for `jmethodID`, and primitive JNI typedefs like `jint`, `jsize`, `jshort`, `jchar`, and `jboolean`. Their definitions are outside this chunk, so their concrete layouts cannot be confirmed here.

Integration role: this file appears to serve as ABI fixture data for the LTTng UST Java Util Logging JNI shared library. The visible section closes the `<abi-instr>` and `<abi-corpus>` elements, so this is structurally the final part of the ABI description.

Risks: the data is highly ID-linked; changing or regenerating earlier type IDs can invalidate references even if these signatures look unchanged. Variadic JNI signatures and `__va_list_tag*` are ABI-sensitive across compiler/platform assumptions. Pointer-heavy JNI signatures also depend on consistent typedef modeling.

Study notes: read this as declarative ABI metadata, not executable code. The comments are the human-readable signature source of truth in this chunk; the XML `type-id` references are what ABI tooling will actually compare.
