# Research: sources/lttng-modules/src/lttng-bytecode-specialize.c

Source group: `group-007306-f884b64dcad6`
Grouped report: `Docs/researches/groups/group-007306-f884b64dcad6_research.md`

## `sources/lttng-modules/src/lttng-bytecode-specialize.c`
- Purpose: rewrites validated generic bytecode into a more concrete, event-specific form by resolving payload/context symbol lookups and replacing generic loads/comparators with specialized opcodes and side-data.
- Important symbols/config:
  - `lttng_bytecode_specialize()` is the pass driver.
  - Runtime side-data management: `bytecode_reserve_data()` and `bytecode_push_data()`.
  - Specialization helpers: `specialize_load_field()`, `specialize_get_index()`, `specialize_context_lookup()`, `specialize_payload_lookup()`, `specialize_load_object()`.
- Dependencies:
  - Needs event schema metadata (`lttng_kernel_event_desc`, field/type descriptors, context tables) from `events-internal.h`.
  - Uses `bytecode_runtime->data` as an auxiliary area for resolved `bytecode_get_index_data`.
- Integration role:
  - Sits between validation and interpretation: generic ops like `GET_SYMBOL` become `GET_INDEX_U16`, and generic `LOAD_FIELD` may become fixed-width loads when byte order and user-memory constraints allow it.
  - Encodes resolved field metadata into `runtime->data` so the interpreter can execute without name lookups.
- Risks:
  - App-context root traversal is not implemented; nested structs/variants are also rejected.
  - Arrays/sequences only specialize for bytewise integer element types; string-vs-nonstring encoding changes object modeling.
  - The pass mutates opcode stream in place and grows side-data dynamically; offset/allocation correctness is critical.
  - Double support is still rejected, so numeric specialization is effectively integer-only here.
- Study notes:
  - `specialize_load_object()` defines the type-model contract consumed later by the interpreter.
  - Payload lookup computes stack offsets manually from event field layout conventions visible here; this is important for ABI/runtime coupling.
  - The distinction between “root lookup” and “nested indexing” is central: symbol resolution happens first, then `GET_INDEX_*` specializes further traversal.
