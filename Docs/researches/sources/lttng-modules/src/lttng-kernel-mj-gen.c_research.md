# Research: sources/lttng-modules/src/lttng-kernel-mj-gen.c

Source group: `group-007308-be8d16c6f383`
Grouped report: `Docs/researches/groups/group-007308-be8d16c6f383_research.md`

## `sources/lttng-modules/src/lttng-kernel-mj-gen.c`
Purpose: small stateful JSON emitter for internal metadata generation.

Important symbols/configuration: `lttng_kernel_mj_gen_init()` initializes the session-local stack; state machine uses `STATE_*` bitmasks to track init/array/object and empty/non-empty cases; public emitters are `lttng_kernel_mj_gen_null/bool/uint/sint/str/raw/open_array/close_array/open_obj/close_obj()`.

Dependencies: writes through `lttng_metadata_print*()` into the session metadata cache; stores state in `session->priv->mj_gen`; relies on `LTTNG_KERNEL_MJ_GEN_STACK_DEPTH` from internal headers.

Integration role: provides structured JSON emission for newer metadata formats without each caller manually managing commas, quoting, and nesting.

Risks: stack overflow/underflow return `-ENOSPC`/`-EINVAL`; key emission is only valid in object state; numeric formatting uses fixed 32-byte buffers, which is fine for 64-bit integers but worth preserving if types expand.

Study notes: `gen_quoted_str()` is the important correctness routine because it escapes control characters, `"` and `\` as `\u00xx`. The comma/key/state helpers are intentionally minimal and assume callers maintain valid open/close pairing.
