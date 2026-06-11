# Research: sources/lttng-modules/include/lttng/lttng-kernel-mj-gen-internal.h

Source group: `group-007304-952e099d24af`
Grouped report: `Docs/researches/groups/group-007304-952e099d24af_research.md`

## `sources/lttng-modules/include/lttng/lttng-kernel-mj-gen-internal.h`
Internal API for metadata JSON generation. It exposes stateful emitters for JSON primitives, objects, arrays, and raw formatted values, backed by a small fixed-depth state stack in `lttng_kernel_mj_gen_private`.
Key symbols are `lttng_kernel_mj_gen_init`, primitive emitters, `*_open_*`/`*_close_*`, and `LTTNG_KERNEL_MJ_GEN_STACK_DEPTH`. It depends on `struct lttng_kernel_session` and `wrapper/stdarg.h`. Main risk is explicit in the API: `lttng_kernel_mj_gen_raw*` bypasses escaping/validation and can corrupt metadata JSON if callers misuse it.
