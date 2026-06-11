# Research: sources/lttng-ust/extras/abi/2.9/x86_64-pc-linux-gnu/liblttng-ust-java.so.0.xml

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/lttng-ust/extras/abi/2.9/x86_64-pc-linux-gnu/liblttng-ust-java.so.0.xml`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/lttng-ust/extras/abi/2.9/x86_64-pc-linux-gnu/liblttng-ust-java.so.0.xml/chunk-41fa3723b0e1-00001-of-00002_research.md` |
| 2 | 262144-273860 | `Docs/researches/chunks/sources/lttng-ust/extras/abi/2.9/x86_64-pc-linux-gnu/liblttng-ust-java.so.0.xml/chunk-41fa3723b0e1-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-41fa3723b0e1-00001-of-00002`

## `sources/lttng-ust/extras/abi/2.9/x86_64-pc-linux-gnu/liblttng-ust-java.so.0.xml`

This is an ABI corpus XML for `liblttng-ust-java.so.0` on `elf-amd-x86_64`. It records exported ELF symbols, dependency libraries, and C/JNI type information extracted from the shared object, apparently generated from `liblttng-ust-java/LTTngUst.c` and related LTTng/JNI headers.

Important exported function symbols visible in this chunk are JNI entry points for `org.lttng.ust.LTTngUst`:

- `Java_org_lttng_ust_LTTngUst_tracepointInt(JNIEnv*, jobject, jstring, jint)`
- `Java_org_lttng_ust_LTTngUst_tracepointIntInt(JNIEnv*, jobject, jstring, jint, jint)`
- `Java_org_lttng_ust_LTTngUst_tracepointLong(JNIEnv*, jobject, jstring, jlong)`
- `Java_org_lttng_ust_LTTngUst_tracepointLongLong(JNIEnv*, jobject, jstring, jlong, jlong)`
- `Java_org_lttng_ust_LTTngUst_tracepointString(JNIEnv*, jobject, jstring, jstring)`

Important exported variable symbols are LTTng tracepoint provider state and tracepoint descriptors:

- `__tracepoint_lttng_ust_java___int_event`
- `__tracepoint_lttng_ust_java___int_int_event`
- `__tracepoint_lttng_ust_java___long_event`
- `__tracepoint_lttng_ust_java___long_long_event`
- `__tracepoint_lttng_ust_java___string_event`
- `__tracepoint_provider_lttng_ust_java`
- weak `__tracepoints__disable_destructors`

Runtime dependencies are explicitly captured: `libc.so.6`, dynamic loader, `liblttng-ust.so.0`, `liblttng-ust-tracepoint.so.0`, `librt.so.1`, `libdl.so.2`, `liburcu-bp.so.6`, `liburcu-cds.so.6`, and `libpthread.so.0`. The library integrates Java callers with LTTng UST tracepoints through JNI, while relying on LTTng tracepoint registration and userspace RCU support.

The ABI-visible LTTng structures include `lttng_ust_tracepoint`, `lttng_ust_tracepoint_probe`, and `lttng_ust_tracepoint_dlopen`. `lttng_ust_tracepoint` is 56 bytes on this ABI and contains `name`, `state`, `probes`, `tracepoint_provider_ref`, `signature`, and 16 bytes of padding. The tracepoint globals also have size 56, matching that layout.

The XML also embeds a large `JNINativeInterface_` definition from `/usr/lib/jvm/default/include/jni.h`, including the function-table layout and JNI primitive/reference typedefs. ABI stability therefore depends not only on LTTng headers but also on the JNI platform headers used during extraction.

Risks and study notes:

- This is generated ABI metadata, not implementation source; behavior inside the JNI functions is not visible in this chunk.
- The exported JNI symbol names encode Java package/class/method names, so Java API renames would be ABI-breaking for native loading.
- Tracepoint symbol names are part of the ABI surface; changing provider/event names or tracepoint layout would affect compatibility.
- The visible `jlong` typedef maps to `long int` on this captured Linux x86_64 environment, so portability should be checked carefully against target JNI headers.
- Because this is only chunk 1 of 2, additional ABI declarations or function-type details may appear later and should be reviewed before making full compatibility conclusions.

### Chunk 2: `chunk-41fa3723b0e1-00002-of-00002`

## `sources/lttng-ust/extras/abi/2.9/x86_64-pc-linux-gnu/liblttng-ust-java.so.0.xml`

This chunk is the tail of an ABI corpus XML file for `liblttng-ust-java.so.0` on `x86_64-pc-linux-gnu`. It defines `function-type` entries, not executable logic. The visible section models JNI-related C function signatures using internal `type-id-*` references, then closes `</abi-instr>` and `</abi-corpus>`.

Important symbols are `type-id-530` through `type-id-551`. They describe function pointer ABI shapes such as field setters, method calls, string/array accessors, weak-reference cleanup, and generic pointer callbacks. Examples include `void (JNIEnv*, jobject, jfieldID, jint)`, `void (JNIEnv*, jobject, jmethodID, ...)`, `void* (JNIEnv*, jarray, jboolean*)`, and `void* (void*)`.

Dependencies are entirely type-reference based. The chunk relies on earlier XML definitions for `JNIEnv*`, `jobject`, `jfieldID`, `jmethodID`, JNI primitive typedefs, array typedefs, pointer types, `__va_list_tag*`, `const jvalue*`, and `void`. Those definitions are not visible here, so their exact layouts cannot be confirmed from this chunk.

Integration role: this file is ABI/binary-tooling metadata, likely consumed by ABI comparison or compatibility tooling. The function-type records preserve callable interface shapes for Java/JNI-facing native library symbols or structs.

Risks and study notes: the variadic signature `type-id-539` and `__va_list_tag*` signature `type-id-537` are ABI-sensitive on x86_64. Any mismatch in JNI typedef sizes, pointer constness, or array/string accessor signatures would affect ABI comparison results. Since only cross-references are present here, validation requires resolving the earlier `type-id` declarations in the same XML.
