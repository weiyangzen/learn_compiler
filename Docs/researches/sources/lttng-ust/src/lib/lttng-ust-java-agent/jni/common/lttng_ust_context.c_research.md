# Research: sources/lttng-ust/src/lib/lttng-ust-java-agent/jni/common/lttng_ust_context.c

Source group: `group-007373-665cd8ef9c65`
Grouped report: `Docs/researches/groups/group-007373-665cd8ef9c65_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/jni/common/lttng_ust_context.c`
Native half of Java application-context support: registers UST context providers, keeps provider state, exposes TLS-backed lookup of serialized context arrays, and implements `get_size`, `record`, and `get_value` callbacks. It depends on the packed ABI shared with `ContextInfoSerializer`, UST context-provider APIs, and thread-local `lttng_ust_context_info_tls`; risk/study note: callback lookup is linear by context name, and `get_size_cb()` computes alignment from the original `offset` rather than cumulative written size, which is worth verifying against ring-buffer expectations.
