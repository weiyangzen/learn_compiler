# Research: sources/lttng-ust/extras/abi/2.12/x86_64-pc-linux-gnu/liblttng-ust-java.so.0.xml

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/lttng-ust/extras/abi/2.12/x86_64-pc-linux-gnu/liblttng-ust-java.so.0.xml`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/lttng-ust/extras/abi/2.12/x86_64-pc-linux-gnu/liblttng-ust-java.so.0.xml/chunk-b9a3277c50c5-00001-of-00002_research.md` |
| 2 | 262144-275552 | `Docs/researches/chunks/sources/lttng-ust/extras/abi/2.12/x86_64-pc-linux-gnu/liblttng-ust-java.so.0.xml/chunk-b9a3277c50c5-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-b9a3277c50c5-00001-of-00002`

## `sources/lttng-ust/extras/abi/2.12/x86_64-pc-linux-gnu/liblttng-ust-java.so.0.xml`

This chunk is the start of a libabigail ABI corpus for `liblttng-ust-java.so.0`, targeting `elf-amd-x86_64`. It records the exported ELF symbols, needed shared libraries, C/JNI type graph, and visible declarations generated from `liblttng-ust-java/LTTngUst.c`, `liblttng-ust-java/lttng_ust_java.h`, LTTng tracepoint headers, and the local JVM `jni.h`.

Important exported function symbols are the JNI entry points for `org.lttng.ust.LTTngUst`: `tracepointInt`, `tracepointIntInt`, `tracepointLong`, `tracepointLongLong`, and `tracepointString`. Their visible signatures all return `void` and accept `JNIEnv*`, `jobject`, an event-name `jstring`, plus one or two payloads (`jint`, `jlong`, or `jstring`). The corresponding declarations point to `LTTngUst.c` lines 26, 39, 53, 66, and 80.

Important exported variable symbols are the LTTng tracepoint objects `__tracepoint_lttng_ust_java___int_event`, `__tracepoint_lttng_ust_java___int_int_event`, `__tracepoint_lttng_ust_java___long_event`, `__tracepoint_lttng_ust_java___long_long_event`, `__tracepoint_lttng_ust_java___string_event`, each with size `56`, plus provider marker `__tracepoint_provider_lttng_ust_java` with size `4`. These integrate the JNI bridge with the LTTng UST tracepoint provider declared in `lttng_ust_java.h`.

Runtime dependencies listed in `<elf-needed>` are `libc`, the x86-64 dynamic loader, `liblttng-ust.so.0`, `liblttng-ust-tracepoint.so.0`, `librt`, `libdl`, `libnuma`, `liburcu-bp`, `liburcu-cds`, and `libpthread`. The dependency set makes this ABI baseline relevant both to Java native loading and to LTTng/URCU runtime compatibility.

The central ABI types visible here include `lttng_ust_tracepoint_dlopen`, `lttng_ust_tracepoint`, `lttng_ust_tracepoint_probe`, and `lttng_ust_tracepoint_destructors_syms`. The chunk also captures a very large `JNINativeInterface_` layout from `/usr/lib/jvm/default/include/jni.h`, plus JNI typedefs such as `JNIEnv`, `jobject`, `jstring`, `jint`, `jlong`, `jvalue`, `JavaVM`, and `jobjectRefType`.

Integration role: this file is likely an ABI reference artifact for the LTTng UST Java native library on x86_64 Linux. It can be used to compare future builds and detect changes in exported JNI functions, tracepoint objects, structure layouts, symbol sizes, or shared-library dependencies.

Risks and study notes: the corpus is architecture- and toolchain-specific. It bakes in x86_64 pointer sizes, `jlong` as `long int`, local JVM header paths, and LTTng tracepoint struct layouts. Changes to JDK headers, LTTng headers, symbol visibility, tracepoint definitions, or linked libraries may produce ABI diffs even when Java-level behavior appears unchanged. This is chunk 1 of 2, so function bodies and later ABI type declarations may be outside the visible prompt.

### Chunk 2: `chunk-b9a3277c50c5-00002-of-00002`

## `sources/lttng-ust/extras/abi/2.12/x86_64-pc-linux-gnu/liblttng-ust-java.so.0.xml`

This chunk is the tail of an ABI XML corpus for `liblttng-ust-java.so.0` on `x86_64-pc-linux-gnu`. The visible content consists entirely of `<function-type>` declarations inside `<abi-instr>`, ending with `</abi-corpus>`.

Important symbols are anonymous ABI type IDs `type-id-531` through `type-id-555`, plus references to earlier type IDs for JNI/JVM C API types: `JNIEnv*`, `jobject`, `jclass`, `jmethodID`, `jfieldID`, primitive JNI typedefs, arrays, strings, weak refs, `jvalue`, `__va_list_tag*`, and raw `void*`/`char*` pointers.

The function signatures model JNI function-table call shapes, including:
- instance/static method invocation forms with variadic, `va_list`, and `const jvalue*` arguments;
- object field setters for primitive/object values;
- short-array access/release and region transfer functions;
- string UTF/UTF-16 release and region-copy functions;
- weak/global reference cleanup shape;
- direct buffer or raw-pointer-returning helpers.

Dependencies visible here are ABI-level references to JNI type definitions and platform ABI types. The XML depends on prior definitions of all referenced `type-id-*` entries, which are not visible in this chunk.

Its integration role is ABI compatibility tracking: tooling can compare this XML against another corpus to detect binary-interface changes in the Java/JNI-facing UST shared library. Because this is generated ABI metadata, correctness depends on stable type IDs, target architecture, compiler/JDK headers, and ABI dumper behavior.

Risks/study notes:
- This is a partial view; no exported functions or type definitions are visible here, only function-type records.
- Variadic JNI signatures are ABI-sensitive and harder to compare semantically than fixed signatures.
- Pointer-heavy JNI APIs make constness and typedef expansion important for ABI diff tools.
- The final `</abi-corpus>` confirms this chunk closes the XML document.
