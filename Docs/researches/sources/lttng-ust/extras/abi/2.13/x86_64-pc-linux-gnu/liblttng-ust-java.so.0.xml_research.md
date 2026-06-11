# Research: sources/lttng-ust/extras/abi/2.13/x86_64-pc-linux-gnu/liblttng-ust-java.so.0.xml

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/lttng-ust/extras/abi/2.13/x86_64-pc-linux-gnu/liblttng-ust-java.so.0.xml`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/lttng-ust/extras/abi/2.13/x86_64-pc-linux-gnu/liblttng-ust-java.so.0.xml/chunk-5d12e4af3de0-00001-of-00002_research.md` |
| 2 | 262144-286436 | `Docs/researches/chunks/sources/lttng-ust/extras/abi/2.13/x86_64-pc-linux-gnu/liblttng-ust-java.so.0.xml/chunk-5d12e4af3de0-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-5d12e4af3de0-00001-of-00002`

## `sources/lttng-ust/extras/abi/2.13/x86_64-pc-linux-gnu/liblttng-ust-java.so.0.xml`

This is an ABI corpus XML snapshot for `liblttng-ust-java.so.0` on `elf-amd-x86_64`. It appears generated from `src/lib/lttng-ust-java/LTTngUst.c` and related headers, and records exported ELF symbols, dynamic library dependencies, type layouts, JNI types, and LTTng UST tracepoint structures for ABI comparison.

Important exported functions are JNI entry points for `org.lttng.ust.LTTngUst`:

- `Java_org_lttng_ust_LTTngUst_tracepointInt(JNIEnv*, jobject, jstring, jint)`
- `Java_org_lttng_ust_LTTngUst_tracepointIntInt(JNIEnv*, jobject, jstring, jint, jint)`
- `Java_org_lttng_ust_LTTngUst_tracepointLong(JNIEnv*, jobject, jstring, jlong)`
- `Java_org_lttng_ust_LTTngUst_tracepointLongLong(JNIEnv*, jobject, jstring, jlong, jlong)`
- `Java_org_lttng_ust_LTTngUst_tracepointString(JNIEnv*, jobject, jstring, jstring)`

The visible ABI depends on `libc`, the dynamic loader, `liblttng-ust.so.1`, `liblttng-ust-tracepoint.so.1`, `liblttng-ust-common.so.1`, `librt`, `libdl`, `libnuma`, and `libpthread`. This positions the library as a JNI bridge from Java into LTTng UST tracepoint emission.

Key ABI data includes LTTng tracepoint metadata structures such as `lttng_ust_tracepoint`, `lttng_ust_tracepoint_probe`, `lttng_ust_probe_desc`, `lttng_ust_event_desc`, `lttng_ust_tracepoint_class`, and `lttng_ust_event_field`. The snapshot also exposes generated tracepoint variables for provider `lttng_ust_java`, including tracepoints for int, int-int, long, long-long, and string events.

JNI integration is central: the file embeds the full `JNINativeInterface_` layout from the platform JDK headers, plus Java primitive typedefs such as `jint`, `jlong`, `jstring`, `jobject`, and `JNIEnv`. ABI stability therefore depends not only on LTTng headers but also on the JDK header ABI used to generate this corpus.

Risks and compatibility notes:

- Exported JNI symbol names are the Java/native contract; renaming Java package/class/methods or changing native signatures breaks loading or invocation.
- `jlong` is recorded as `long int` on this platform, 64 bits here; portability should be checked against other architecture ABI snapshots.
- Tracepoint structs include explicit layout offsets and sizes, so changes in LTTng public headers can produce ABI diffs even if Java-facing methods remain unchanged.
- The file is a partial chunk; later function-type definitions and the closing corpus are not visible, so this note only covers the exposed portion.

Study notes: treat this file as generated ABI evidence, not hand-authored source. The most useful review targets are exported symbol set, `elf-needed` dependencies, JNI function signatures, tracepoint provider variables, and struct layout changes across versions.

### Chunk 2: `chunk-5d12e4af3de0-00002-of-00002`

## `sources/lttng-ust/extras/abi/2.13/x86_64-pc-linux-gnu/liblttng-ust-java.so.0.xml`

This chunk is the tail of an ABI XML corpus for `liblttng-ust-java.so.0` on `x86_64-pc-linux-gnu`. It records function type definitions, not executable logic. The visible portion is dominated by JNI-related function prototypes and closes the `<abi-instr>` and `<abi-corpus>` document.

Important symbols/configuration:

- `function-type` entries `type-id-537` through `type-id-580`.
- All visible function types have `size-in-bits='64'`, matching the x86_64 ABI model for function pointers.
- Common JNI dependency types referenced by ID:
  - `JNIEnv*`: `type-id-307`
  - `jclass`: `type-id-267`
  - `jobject`: `type-id-266`
  - `jmethodID`: `type-id-272`
  - `jfieldID`: `type-id-274`
  - `jsize`: `type-id-270`
  - scalar JNI typedefs such as `jint`, `jlong`, `jshort`, `jfloat`, `jdouble`, `jboolean`, `jbyte`, `jchar`
  - JNI array/string/object types such as `jintArray`, `jlongArray`, `jshortArray`, `jfloatArray`, `jdoubleArray`, `jobjectArray`, `jstring`, `jweak`
- Several call variants are represented:
  - variadic JNI calls, marked with `<parameter is-variadic='yes'/>`
  - `__va_list_tag*` variants
  - `const jvalue*` argument-array variants
- Array/string access signatures appear for primitive arrays and strings, including const input buffers and mutable output buffers.
- `type-id-580` defines a generic `void* (void*)` function type.

Dependencies and integration role:

- This file depends on a complete type graph elsewhere in the same XML document; the chunk only shows references like `type-id-307`, not their definitions.
- It is ABI/binary-tooling data, likely consumed by comparison or compatibility tooling rather than compiled directly.
- The visible signatures model part of the JNI interface surface used by the Java-facing shared object ABI.

Risks:

- Type IDs are positional/schema-linked; changing earlier definitions could alter the meaning of these references.
- Variadic JNI signatures are ABI-sensitive and harder for compatibility tools to reason about than fixed parameter lists.
- Pointer constness matters for compatibility: `const jvalue*`, `const jint*`, `jint*`, etc. are distinct ABI type records here.
- Because this is a partial chunk, exported symbol names and the mapping from these function types to concrete declarations are not visible.

Study notes:

- Treat this file as generated ABI metadata, not hand-authored source.
- For ABI review, compare function type IDs, parameter order, const qualifiers, variadic markers, and return types.
- The closing tags indicate this is the final segment of the ABI corpus.
