# Research: sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-common/org/lttng/ust/agent/context/ContextInfoSerializer.java

Source group: `group-007373-665cd8ef9c65`
Grouped report: `Docs/researches/groups/group-007373-665cd8ef9c65_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-common/org/lttng/ust/agent/context/ContextInfoSerializer.java`
Defines the Java-side ABI for application contexts: 13-byte fixed entries plus a variable strings buffer, then queries retrievers and serializes values before JNI handoff. Important symbols are `DataType`, `ENTRY_LENGTH`, `UST_APP_CTX_PREFIX`, and `SerializedContexts`; risk/study note: this layout must match `struct lttng_ust_jni_ctx_entry` exactly, and strings use `writeChar('\0')`, which writes two zero bytes despite comments describing 1-byte C-string terminators.
