# Research: sources/lttng-ust/extras/abi/2.13/x86_64-pc-linux-gnu/liblttng-ust-context-jni.so.0.xml

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/lttng-ust/extras/abi/2.13/x86_64-pc-linux-gnu/liblttng-ust-context-jni.so.0.xml`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/lttng-ust/extras/abi/2.13/x86_64-pc-linux-gnu/liblttng-ust-context-jni.so.0.xml/chunk-c6edffa2a779-00001-of-00002_research.md` |
| 2 | 262144-264811 | `Docs/researches/chunks/sources/lttng-ust/extras/abi/2.13/x86_64-pc-linux-gnu/liblttng-ust-context-jni.so.0.xml/chunk-c6edffa2a779-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-c6edffa2a779-00001-of-00002`

## `sources/lttng-ust/extras/abi/2.13/x86_64-pc-linux-gnu/liblttng-ust-context-jni.so.0.xml`

This is a libabigail ABI corpus dump for `liblttng-ust-context-jni.so.0`, targeting `elf-amd-x86_64`. It records the exported ABI of the LTTng-UST Java JNI context provider library, not handwritten implementation source. The visible chunk maps the shared object back to C source paths under `src/lib/lttng-ust-java-agent/jni/common`, mainly `lttng_ust_context.c` and `lttng_ust_context.h`.

Important exported symbols are narrow: two global JNI functions and one global TLS variable. `Java_org_lttng_ust_agent_context_LttngContextApi_registerProvider(JNIEnv*, jobject, jstring)` returns `jlong` and is declared from `lttng_ust_context.c:323`; `Java_org_lttng_ust_agent_context_LttngContextApi_unregisterProvider(JNIEnv*, jobject, jlong)` returns `void` and is declared from `lttng_ust_context.c:385`. The TLS variable `lttng_ust_context_info_tls` has type `struct lttng_ust_jni_tls`, size 32 bytes, and default ELF visibility.

The main ABI-relevant local data structures are `struct lttng_ust_jni_tls` and `struct lttng_ust_jni_ctx_entry`. `lttng_ust_jni_tls` contains pointers plus lengths for context entries and string storage: `ctx_entries`, `ctx_entries_len`, `ctx_strings`, and `ctx_strings_len`. `lttng_ust_jni_ctx_entry` contains a `context_name_offset`, a one-byte `type`, and a union value capable of holding integer, long, double, float, byte, short, boolean, or string-offset payloads. The struct is recorded as 104 bits, which is unusual-looking but reflects ABI layout including the one-byte type plus alignment/padding behavior captured by the tool.

Runtime dependencies listed in `<elf-needed>` are `libc.so.6`, `ld-linux-x86-64.so.2`, `liblttng-ust.so.1`, `liblttng-ust-tracepoint.so.1`, `liblttng-ust-common.so.1`, `librt.so.1`, `libdl.so.2`, `libnuma.so.1`, and `libpthread.so.0`. The ABI also embeds a large portion of the JNI interface types from `/usr/lib/jvm/default/include/jni.h`, including `JNINativeInterface_`, `JNIInvokeInterface_`, `JNIEnv`, `JavaVM`, JNI primitive typedefs, reference typedefs, and many function-pointer signatures.

Integration-wise, this file likely serves as a versioned ABI baseline for the JNI context library on x86_64 Linux. The Java side is expected to bind to the exact JNI symbol names under `org.lttng.ust.agent.context.LttngContextApi`, while native LTTng-UST uses the TLS context buffer to expose per-thread Java-provided context data.

Risks are mostly ABI drift risks: changing exported JNI names, return types, parameter types, ELF visibility, TLS variable layout, or struct field ordering would alter this XML and may break ABI compatibility checks. The ABI is also sensitive to the JDK headers and platform ABI used to generate it; regenerating with a different JNI header version or architecture could create noisy diffs unrelated to LTTng logic. Because this is chunk 1 of 2, do not assume the complete function-type set or closing corpus content from this partial view alone.

Study notes: treat this as generated binary-interface evidence. The highest-signal parts are the `<elf-needed>` dependencies, `<elf-function-symbols>`, `<elf-variable-symbols>`, and the `function-decl`/`var-decl` entries tied to `lttng_ust_context.c` and `.h`; most of the long JNI type table is supporting ABI vocabulary rather than project-specific behavior.

### Chunk 2: `chunk-c6edffa2a779-00002-of-00002`

## `sources/lttng-ust/extras/abi/2.13/x86_64-pc-linux-gnu/liblttng-ust-context-jni.so.0.xml`

**Purpose:** Partial ABI corpus XML for `liblttng-ust-context-jni.so.0` on `x86_64-pc-linux-gnu`. This chunk records function type signatures used by ABI tooling, likely for compatibility comparison.

**Important symbols/configuration:** Visible `function-type` entries define 64-bit function signatures:
- `type-id-538`: `void (JNIEnv*, jstring, jsize, jsize, char*)`
- `type-id-539`: `void (JNIEnv*, jstring, jsize, jsize, jchar*)`
- `type-id-540`: `void (JNIEnv*, jweak)`
- `type-id-541`: `void* (JNIEnv*, jarray, jboolean*)`
- `type-id-542`: `void* (JNIEnv*, jobject)`
- The preceding truncated entry returns `void` and includes `JNIEnv*`, `jstring`, and `const jchar*`.

**Dependencies:** The ABI depends on JNI type definitions referenced indirectly by `type-id-*`: `JNIEnv*`, `jstring`, `jsize`, `jchar*`, `jweak`, `jarray`, `jboolean*`, `jobject`, `char*`, and `void*`.

**Integration role:** This XML chunk contributes type information to the ABI corpus under `<abi-instr>`, ending the document with `</abi-instr>` and `</abi-corpus>`. ABI comparison tools can use these signatures to validate JNI-facing binary compatibility.

**Risks:** Type IDs are opaque in this chunk; correctness depends on matching definitions elsewhere in the same XML. Any mismatch in pointer constness, return type, or JNI typedef resolution would affect ABI compatibility checks.

**Study notes:** This is generated ABI metadata rather than hand-written source. Focus on signature stability: parameter order, pointer types, JNI typedefs, and return types are the meaningful elements visible here.
