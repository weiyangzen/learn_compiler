# Research: sources/lttng-ust/src/common/events.h

Source group: `group-007370-ce43764f8fbe`
Grouped report: `Docs/researches/groups/group-007370-ce43764f8fbe_research.md`

## `sources/lttng-ust/src/common/events.h`
- Central internal tracing model header. It defines UST-side session/channel/event/enabler/private structs, bytecode containers, context fields, counter key metadata, hash table wrappers, and transport registration types that other tracer components build against.
- ABI-relevant pieces include `union lttng_ust_abi_args`, `struct lttng_ust_abi_objd_ops`, `struct lttng_ust_bytecode_node`, context/event/channel private layouts, and inline type-casting helpers like `lttng_ust_get_type_integer()`. `lttng_ust_dl_update()` is explicitly marked as ABI between `liblttng-ust` and `liblttng-ust-dl`.
- Important integration points are the enabler hierarchy (`lttng_event_enabler_common` plus recorder/notifier/counter specializations), event private objects, `lttng_transport` / `lttng_counter_transport`, and the inline selectors `lttng_get_event_ht_from_enabler()` / `lttng_get_event_list_head_from_enabler()` that route behavior by enabler type.
- Dependencies are `urcu` intrusive lists/hash lists, public `lttng/ust-events.h`, and local macros/context-provider headers. Risks/study points: many weak refs and backward refs, compile-time feature gates for counters, several fixed-size token/key limits, and private/public object pairing means layout changes have broad impact.
