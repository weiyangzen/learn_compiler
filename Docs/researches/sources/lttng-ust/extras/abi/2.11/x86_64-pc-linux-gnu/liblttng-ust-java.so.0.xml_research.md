# Research: sources/lttng-ust/extras/abi/2.11/x86_64-pc-linux-gnu/liblttng-ust-java.so.0.xml

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/lttng-ust/extras/abi/2.11/x86_64-pc-linux-gnu/liblttng-ust-java.so.0.xml`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/lttng-ust/extras/abi/2.11/x86_64-pc-linux-gnu/liblttng-ust-java.so.0.xml/chunk-65e93faf9646-00001-of-00002_research.md` |
| 2 | 262144-275552 | `Docs/researches/chunks/sources/lttng-ust/extras/abi/2.11/x86_64-pc-linux-gnu/liblttng-ust-java.so.0.xml/chunk-65e93faf9646-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-65e93faf9646-00001-of-00002`

## `sources/lttng-ust/extras/abi/2.11/x86_64-pc-linux-gnu/liblttng-ust-java.so.0.xml`

This is an ABI descriptor for the x86_64 ELF shared object `liblttng-ust-java.so.0`, not implementation logic. Its purpose is to freeze the library’s externally visible contract: SONAME, DT_NEEDED dependencies, exported symbols, data symbol sizes, and the exact C/JNI type graph recovered from the built binary. In this chunk, the visible public surface is small and focused: five exported JNI entrypoints from `liblttng-ust-java/LTTngUst.c` (`Java_org_lttng_ust_LTTngUst_tracepointInt`, `...IntInt`, `...Long`, `...LongLong`, `...String`) plus exported tracepoint objects from `liblttng-ust-java/lttng_ust_java.h` (`__tracepoint_lttng_ust_java___*`) and the provider ref `__tracepoint_provider_lttng_ust_java`.

Important configuration and dependency facts are explicit. The ELF dependencies are `liblttng-ust.so.0`, `liblttng-ust-tracepoint.so.0`, `libc.so.6`, `librt.so.1`, `libdl.so.2`, `libnuma.so.1`, `liburcu-bp.so.6`, `liburcu-cds.so.6`, `libpthread.so.0`, and the dynamic loader. The ABI model records `lttng_ust_tracepoint`, `lttng_ust_tracepoint_probe`, `lttng_ust_tracepoint_dlopen`, and `lttng_ust_tracepoint_destructors_syms`, showing this JNI shim is tightly integrated with LTTng UST’s tracepoint registration/destructor machinery. It also embeds a very large slice of JNI ABI from `/usr/lib/jvm/default/include/jni.h`, including `JNINativeInterface_`, `JNIEnv`, `JavaVM`, `jstring`, `jint`, `jlong`, and related function-pointer signatures. That indicates the Java bridge is compiled against the platform JNI headers and its ABI compatibility depends on those native signatures staying aligned.

Integration role: this file is useful for ABI regression checks across releases of the Java tracing bridge. The exported JNI methods correspond to simple payload shapes visible here: event name plus one or two `jint`/`jlong` payloads, or a string payload. The exported `__tracepoint_lttng_ust_java___*` variables indicate that consumers or the tracing runtime may bind to named tracepoints directly, so these objects are part of the externally relevant binary contract, not just private implementation detail.

Risks and study notes: the contract is architecture- and build-specific (`elf-amd-x86_64`, `2.11`, Linux GNU), so structure sizes, padding, and symbol details should not be generalized to other targets. The tracepoint object size is fixed here at 56 bytes; any upstream layout change in LTTng headers could create ABI drift even if source-level APIs look unchanged. JNI symbol names are mangled and signature-sensitive, so Java-side method declaration changes would break native linkage. Because this is only chunk `1/2`, treat the type graph as partial; the visible section is already enough to study the public exports and main dependencies, but not enough to claim complete coverage of all recorded types or functions in the corpus.

### Chunk 2: `chunk-65e93faf9646-00002-of-00002`

## `sources/lttng-ust/extras/abi/2.11/x86_64-pc-linux-gnu/liblttng-ust-java.so.0.xml`

This chunk is the tail of an ABI corpus XML file for `liblttng-ust-java.so.0` on `x86_64-pc-linux-gnu`. The visible content consists entirely of `<function-type>` declarations inside `<abi-instr>`, followed by closing `</abi-corpus>` tags. It appears to encode ABI-level type signatures, not executable logic.

Important symbols are anonymous ABI type IDs `type-id-531` through `type-id-555`, plus one preceding truncated function type. These describe JNI-related function pointer signatures using `JNIEnv*`, `jobject`, `jclass`, `jmethodID`, `jfieldID`, array/string/reference typedefs, primitive JNI typedefs, `__va_list_tag*`, `const jvalue*`, and raw pointers. Several signatures model JNI method invocation variants: fixed `const jvalue*`, `va_list`, and variadic `...`. Others model field setters, array region access/release, string access/release, weak reference deletion, and generic `void*` callbacks.

Dependencies visible in this chunk are ABI type references only: each parameter and return links to earlier `type-id-*` definitions not included here. The file depends structurally on ABI XML consumers understanding these IDs, JNI typedefs, pointer types, variadic parameters, and `size-in-bits='64'` function pointer sizing.

Its integration role is as ABI/binary-tooling metadata. The stable IDs and signatures likely allow comparison or validation of the exported/shared-library ABI for the Java UST component against expected JNI-compatible layouts. The chunk closes the ABI instruction and corpus, so malformed edits here would affect parsability of the whole ABI description.

Risks and study notes: this is generated-looking ABI data, so manual edits are high risk unless synchronized with the actual binary/header source. The main compatibility-sensitive areas are variadic signatures, `va_list` representation on x86_64, `const` pointer distinctions, JNI primitive typedef widths, and object/reference typedef identity. Because the referenced type definitions are outside the chunk, do not assume exact primitive sizes beyond the repeated `size-in-bits='64'` on the function-type records.
